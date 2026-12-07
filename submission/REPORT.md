# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Vũ Trọng Quang · MSSV: 2A202603535 · Mã học viên (`--team`): `2A202603535`

Máy đo: CPU AMD Ryzen 7 7735HS, số lõi 16, RAM 16GB, hệ điều hành Windows 11, compose dùng: `compose.small.yaml` (giới hạn 2 CPU core cho mỗi container DB).

Quy ước: mọi con số đều trích từ `results/` kèm đường dẫn tệp và dòng/tham số.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng, TLS & API Gateway | 15 | Handshake/keep-alive kết nối liên mạng nội bộ và xác thực token |
| Nạp hồ sơ thẻ & feature store | 15 | Đọc lịch sử gần nhất và tính 10 feature tiền giao dịch (velocity 24h, số dư) |
| Rule engine | 10 | Đánh giá luật cứng (hạn mức, blacklist, địa lý, thẻ khoá) |
| Tra vector | ≤ 25 (p99) | Truy vấn kNN hàng xóm gần nhất để chấm điểm tương đồng gian lận |
| Chấm điểm ML tổng hợp | 15 | Kết hợp điểm hàng xóm với mô hình phân loại rủi ro |
| Ghi log, audit & đóng gói phản hồi | 10 | Ghi vết kiểm toán đồng bộ và trả quyết định cho cổng thanh toán |
| Dự phòng (headroom) | 10 | Biên chịu dao động đuôi mạng/GC/scheduler tránh vượt trần 100 ms |

Lý do đặt SLO trên p99 thay vì trung bình: độ trễ hệ thống có phân phối lệch phải (heavy-tail); trung bình thấp vẫn có thể che giấu hàng loạt yêu cầu bị nghẽn hàng đợi hoặc GC pause. Với 2 000 giao dịch/giây (TPS), 1% tương ứng 20 giao dịch/giây bị chậm; trong luồng nối tiếp nhiều bước, độ trễ đuôi bị khuếch đại và nếu vượt ngân sách 100 ms, giao dịch bị đẩy sang giám sát bất đồng bộ khiến gian lận lọt qua trước khi phát hiện.

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng 2, `index=none`): `p50_ms = 12.251 ms`, `p99_ms = 21.096 ms` (1 client, ~70 000 dòng × 10 chiều). Ở quy mô này và 1 client, exact search vừa kịp ngưỡng ≤ 25 ms nhưng không còn đủ biên cho tải đồng thời (hàng đợi sẽ đẩy p99 vượt 25 ms ngay khi có vài client song song). Do exact search quét tuyến tính $O(N \cdot d)$, nội suy theo số dòng ($70\,000 \times 25 / 21.096 \approx 82\,954$ dòng) cho thấy từ quy mô **~85 000–100 000 dòng trở lên** (hoặc ngay ở quy mô hiện tại khi có đa luồng đồng thời) bắt buộc phải dùng ANN.

**A3.** Đầu gối trong `results/ramp.csv` (dòng 9–15, `pg-hnsw`, `ef_search=40`; dòng 2–8 là lượt lỗi kết nối `qps=0.0`) và `results/ramp.png`: đầu gối nằm tại **`conc = 4`** với `QPS = 1079.0`, `p99_ms = 6.81 ms`, `server_cores = 1.8` (dòng 11). Từ `conc = 8` (`QPS = 1062.4`, `p99_ms = 12.88 ms`, `server_cores = 1.94`, dòng 12) trở đi, 2 core giới hạn của `compose.small.yaml` đã bão hoà: QPS đi ngang quanh ~1 060–1 083 rồi giảm, trong khi p99 tăng vọt lên `26.36 ms` tại `conc = 16` (vượt SLO 25 ms, dòng 13) và `155.81 ms` tại `conc = 64` (dòng 15). Kiểm định luật Little $L = X \cdot R$ (`littles_L` so với `conc`): `conc=1` → `1.0`; `conc=2` → `1.91`; `conc=4` → `3.77`; `conc=8` → `7.14`; `conc=16` → `15.08`; `conc=32` → `28.25`; `conc=64` → `60.06` (xấp xỉ `conc`, hơi thấp hơn do overhead phía client và các request lỗi ở tải cao). Với 2 000 TPS giờ cao điểm, số replica tối thiểu lý thuyết tại đỉnh đầu gối là $\lceil 2000 / 1079.0 \rceil = 2$; để vận hành an toàn dưới đầu gối (~70% công suất ≈ 755 QPS/replica, giữ p99 < 10 ms) và dự phòng chịu lỗi N+1 cần **3–4 replica** (tính theo $\lceil 2000 / 755 \rceil = 3$ replica chạy tải + 1 replica dự phòng).

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (`results/sweep.csv`, kèm `results/pareto.png`):

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| `pg-hnsw` | `m=16,ef_construction=64` (mặc định) | 79.7 | 371.1 | 892.5 | `ef_search=20` (`sweep.csv` dòng 3) | 0.9076 | 1345.6 |
| `pg-vchordrq` | `lists=300,build_threads=4` (mặc định) | 15.1 | 394.3 | 905.9 | `probes=10` (`sweep.csv` dòng 11) | 0.9027 | 1009.6 |
| `qd-int8` | `m=16,ef_construct=64`, nén int8 (mặc định) | 12.1 | 755.0 *(402.0 ở `state.json` dòng 23)* | 660.9 | `ef=32` (`sweep.csv` dòng 16) | 0.9037 | 1828.0 |

VectorChord (`pg-vchordrq`) build nhanh hơn `pg-hnsw` khoảng **5,3 lần** (`15.1 s` so với `79.7 s`) nhờ phân cụm IVF + mã hoá RaBitQ thay vì chèn từng đỉnh vào đồ thị nhiều tầng; cái giá phải trả tại ngưỡng recall ≥ 0,90 là QPS giảm ~25% (`1009.6` so với `1345.6`), `p99_ms` tăng ~51% (`17.75 ms` ở dòng 11 so với `11.74 ms` ở dòng 3), đồng thời dễ bị trôi tâm cụm khi dữ liệu đổi phân phối. Về `halfvec` (chưa đo trực tiếp trong `sweep.csv`, giải thích theo cơ chế): lưu trữ float16 thay vì float32 giúp giảm ~50% dung lượng vector/index, nhờ đó đồ thị lọt vừa cache L3/RAM tốt hơn và giảm một nửa băng thông đọc bộ nhớ khi tính khoảng cách, giúp QPS tăng.

**B2.** Ba lần chạy lại hợp lệ cùng điểm `pg-hnsw, ef_search=40` (`results/sweep.csv` dòng 4, 21, 22; dòng 20 lỗi `errors=8, qps=0.0`): QPS lần lượt là `978.6`, `892.8`, `902.8` (dao động ~1,1% trong cùng một lần build và ~9,6% giữa hai lần build/phiên chạy khác nhau); recall lần lượt là `0.9524`, `0.9562`, `0.9562` (chênh `0.0038` giữa 2 lần build do tính ngẫu nhiên khi dựng tầng HNSW). Do đó, khác biệt tối thiểu đáng tin giữa hai cấu hình phải vượt nhiễu đo: tối thiểu **≥ 10–15% về QPS** và **≥ 0,005–0,01 về recall** (trừ khi chạy lặp lại nhiều lần ở cùng phiên để kiểm định).

**B3.** Bảng PaySim (`results/fraud.csv`, toàn bộ 24 lần đo dòng 2–25):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| `none` | `exact` (dòng 2) | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 21.096 |
| `hnsw` (lần 1) | `m=16,ef_construction=64`, `ef_search=5` (dòng 3) | 0.4865 | 0.5006 | 0.8886 | 0.9666 | 1.305 |
| `hnsw` (lần 1) | `m=16,ef_construction=64`, `ef_search=10` (dòng 4) | 0.9680 | 1.0000 | 0.8862 | 0.9784 | 1.593 |
| `hnsw` (lần 1) | `m=16,ef_construction=64`, `ef_search=20` (dòng 5) | 0.9712 | 1.0000 | 0.8869 | 0.9786 | 1.498 |
| `hnsw` (lần 1) | `m=16,ef_construction=64`, `ef_search=40` (dòng 6) | 0.9740 | 1.0000 | 0.8889 | 0.9790 | 1.625 |
| `hnsw` (lần 1) | `m=16,ef_construction=64`, `ef_search=100` (dòng 7) | 0.9795 | 1.0000 | 0.8904 | 0.9795 | 2.045 |
| `hnsw` (lần 2) | `m=16,ef_construction=64`, `ef_search=5` (dòng 21) | 0.4777 | 0.5006 | 0.8725 | 0.9620 | 2.427 |
| `hnsw` (lần 2) | `m=16,ef_construction=64`, `ef_search=10..100` (dòng 22–25) | 0.9500–0.9674 | 1.0000 | 0.8632–0.8714 | 0.9740–0.9761 | 2.101–2.816 |
| `ivfflat` | `lists=265`, `probes=1` (dòng 8) | 0.8756 | 0.9991 | 0.8926 | 0.9779 | 1.459 |
| `ivfflat` | `lists=265`, `probes=2..32` (dòng 9–12) | 0.9787–1.0000 | 1.0000 | 0.8906–0.8915 | 0.9792–0.9796 | 1.905–7.958 |
| `hnsw` (lần 1) | `m=4,ef_construction=16`, `ef_search=5` (dòng 13) | 0.4679 | 0.5005 | 0.8595 | 0.9643 | 2.079 |
| `hnsw` (lần 1) | `m=4,ef_construction=16`, `ef_search=10..40` (dòng 14–16) | 0.8733–0.8913 | 1.0000 | 0.8641–0.8831 | 0.9771–0.9787 | 1.815–2.120 |
| `hnsw` (lần 2) | `m=4,ef_construction=16`, `ef_search=5` (dòng 17) | 0.4494 | 0.5005 | 0.8796 | 0.9661 | 2.148 |
| `hnsw` (lần 2) | `m=4,ef_construction=16`, `ef_search=10..40` (dòng 18–20) | 0.8467–0.8790 | 1.0000 | 0.8811–0.8862 | 0.9769–0.9788 | 1.911–2.115 |

- **B3a.** Các cấu hình có `fill < 1`: HNSW với `ef_search=5` (`fill = 0.5006` ở `m=16` dòng 3/21; `fill = 0.5005` ở `m=4` dòng 13/17) và `ivfflat` với `probes=1` (`fill = 0.9991` dòng 8). Nguyên nhân: `hnsw.ef_search = 5` giới hạn kích thước hàng đợi ứng viên nhỏ hơn `k = 10` nên pgvector chỉ trả tối đa ~5 dòng; còn `probes = 1` chỉ quét 1 cluster, nếu cluster đó có dưới 10 điểm thì trả thiếu. SQL **không** phát sinh exception khi trả về thiếu dòng. Trong production cần giám sát bằng metric `knn_fill_ratio = returned_rows / k` (cảnh báo ngay nếu `< 1.0`).
- **B3b.** Khi giảm `ef_search=5` trên `m=16`, recall sụt mạnh xuống `0.4865` (lần 1, dòng 3) và `0.4777` (lần 2, dòng 21), tức giảm ~0,51–0,52 so với exact (`1.0`), nhưng `catch@1%` chỉ giảm `0.0029` ở lần 1 (`0.8886` so với `0.8915`) và `0.0190` ở lần 2 (`0.8725`). Với `m=4, ef_search=10..40` (dòng 14–16, 18–20), recall đạt `0.8467–0.8913` còn `catch@1%` đạt `0.8641–0.8862` — chênh lệch giữa hai cấu hình này (`~0.01–0.02`) ngang ngửa biên dao động giữa các lần build ngẫu nhiên (`m=16, ef_search=100` lần 1 là `0.8904` so với lần 2 là `0.8714`, chênh `0.0190`). Cơ chế: công thức chấm điểm dùng trọng số $1/(d + 0.001)$ nên 1–3 hàng xóm gần nhất (trùng mẫu gian lận rõ rệt) chi phối điểm số, còn các hàng xóm thứ 6–10 ít ảnh hưởng khi `ef_search=5`; ngược lại, đồ thị thưa `m=4` có thể bỏ sót đường đi tới đúng hàng xóm gần nhất ở vùng biên. Kết luận cho hội đồng: đặt SLO trên **cả hai** — `recall@k` làm guardrail kỹ thuật phát hiện hỏng index và `catch@1%` (trên tập kiểm thử định kỳ) làm KPI nghiệp vụ.
- **B3c.** Trên PaySim 70K dòng, exact có `p99 = 21.096 ms` (dòng 2), còn ANN (`hnsw m=16, ef_search=40`, dòng 6) chỉ tốn `p99 = 1.625 ms` (nhanh hơn ~13×) trong khi vẫn giữ `catch@1% = 0.8889` (chênh `0.0026` so với exact `0.8915`). Ở quy mô 100 triệu giao dịch (tăng ~1 429 lần), độ trễ exact $O(N)$ tăng tuyến tính lên ước tính **~30 giây/truy vấn** và ngốn hàng chục GB băng thông RAM mỗi lượt quét, hoàn toàn phá vỡ ngân sách 25 ms; ANN tăng theo $O(\log N)$ vẫn giữ p99 ở mức vài ms.
- **B3d.** Khi tỉ lệ gian lận PaySim trôi mạnh theo tuần và xuất hiện kịch bản mới, hồ sơ cũ không đại diện cho mẫu mới nên dù `recall@k` trên index vẫn cao, `catch@1%` vẫn giảm. Vì vậy Phần D bắt buộc `insert_lag_p99_s ≤ 2 s` để các ca gian lận vừa xác nhận lập tức tham gia tra cứu.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`, 180K dòng, $k=10$, `ef_search=40`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (0.0978) | `post-filter` (dòng 2) | 0.390 | 0.3793 | 2.852 | 0 | `HNSW index scan` |
| 1 (0.0978) | `iterative-strict` (dòng 3) | 1.000 | 0.9297 | 2.648 | 0 | `HNSW index scan` |
| 1 (0.0978) | `iterative-relaxed` (dòng 4) | 1.000 | 0.9353 | 2.369 | 0 | `HNSW index scan` |
| 1 (0.0978) | `exact-btree` (dòng 5) | 1.000 | 1.0000 | 19.037 | 0 | `btree bitmap + sort` |
| 1 (0.0978) | `rls` (dòng 6) | 0.390 | 0.3793 | 5.991 | 0 | `HNSW index scan` |
| 1 (0.0978) | `rls-iterative` (dòng 7) | 1.000 | 0.9297 | 7.112 | 0 | `HNSW index scan` |
| 1 (0.0978) | `qdrant` (dòng 8) | 1.000 | 0.9933 | 6.779 | 0 | `qdrant filtered HNSW: 17605 points match` |
| 18 (0.0104) | `post-filter` (dòng 9) | 0.047 | 0.0460 | 1.685 | 0 | `HNSW index scan` |
| 18 (0.0104) | `iterative-strict` (dòng 10) | 1.000 | 0.9137 | 12.069 | 0 | `HNSW index scan` |
| 18 (0.0104) | `iterative-relaxed` (dòng 11) | 1.000 | 0.9430 | 9.039 | 0 | `HNSW index scan` |
| 18 (0.0104) | `exact-btree` (dòng 12) | 1.000 | 1.0000 | 5.197 | 0 | `btree bitmap + sort` |
| 18 (0.0104) | `rls` (dòng 13) | 0.047 | 0.0460 | 6.006 | 0 | `HNSW index scan` |
| 18 (0.0104) | `rls-iterative` (dòng 14) | 1.000 | 0.9137 | 13.455 | 0 | `HNSW index scan` |
| 18 (0.0104) | `qdrant` (dòng 15) | 1.000 | 1.0000 | 6.129 | 0 | `qdrant payload-index scan (exact): 1864 points` |
| 95 (0.0020) | `post-filter` (dòng 16) | 1.000 | 1.0000 | 1.586 | 0 | `btree bitmap + sort` |
| 95 (0.0020) | `iterative-strict` (dòng 17) | 1.000 | 1.0000 | 1.666 | 0 | `btree bitmap + sort` |
| 95 (0.0020) | `iterative-relaxed` (dòng 18) | 1.000 | 1.0000 | 1.689 | 0 | `btree bitmap + sort` |
| 95 (0.0020) | `exact-btree` (dòng 19) | 1.000 | 1.0000 | 1.758 | 0 | `btree bitmap + sort` |
| 95 (0.0020) | `rls` (dòng 20) | 1.000 | 1.0000 | 5.682 | 0 | `btree bitmap + sort` |
| 95 (0.0020) | `rls-iterative` (dòng 21) | 1.000 | 1.0000 | 8.123 | 0 | `btree bitmap + sort` |
| 95 (0.0020) | `qdrant` (dòng 22) | 1.000 | 1.0000 | 5.010 | 0 | `qdrant payload-index scan (exact): 358 points` |

- **C1.** Fill kỳ vọng tính tay bằng `(ef_search × tỉ lệ chi nhánh) / k`:
  - Chi nhánh 1 (`0.0978`): $(40 \times 0.0978) / 10 = 0.3912$, khớp số đo `0.390` ở cả `post-filter` và `rls` (`results/branch.csv` dòng 2, 6).
  - Chi nhánh 18 (`0.0104`): $(40 \times 0.0104) / 10 = 0.0416$, khớp số đo `0.047` (dòng 9, 13).
  - Chi nhánh 95 (`0.0020`): tính tay là `0.008` nhưng số đo thực tế đạt `1.000` (dòng 16, 20) vì planner Postgres ước lượng chi phí quét B-tree rẻ hơn HNSW nên tự đổi sang `btree bitmap + sort`.
  Giao dịch viên chi nhánh 1% sẽ thấy danh sách hàng xóm gần như rỗng (0–1 dòng thay vì 10), khiến hệ thống chấm điểm sai lệch hoặc bỏ lọt gian lận. Do đó, kiểm thử chỉ kiểm tra `foreign_rows = 0` vẫn báo đạt dù hệ thống đang hỏng nghiệm trọng về `fill` và `recall` (`0.046`).
- **C2.** Ở chi nhánh nhỏ nhất (`branch=95`, 358 dòng), planner chọn `btree bitmap + sort` (dòng 16–21) nên duyệt toàn bộ điểm của chi nhánh và tính khoảng cách chính xác → `recall = 1.0`, `p99 = 1.586–1.758 ms` (không RLS). Ở chi nhánh 10% (`branch=1`, 17 605 dòng), `exact-btree` tốn `p99 = 19.037 ms` (dòng 5), sát ngưỡng 25 ms. Luật chọn đường theo kích thước chi nhánh: nếu số dòng của chi nhánh **< ~2 500 dòng** (tương đương ~1–1,5% bảng, tại đó `exact-btree` tốn ~5 ms như chi nhánh 18 có 1 864 dòng với `p99 = 5.197 ms` ở dòng 12, nhanh hơn `iterative-strict` `12.069 ms` ở dòng 10), dùng `exact-btree`; ngược lại dùng `iterative` HNSW.
- **C3.** So với `iterative-strict`, `iterative-relaxed` nhanh hơn và có recall cao hơn ở chi nhánh 1% (`p99 = 9.039 ms`, `recall = 0.9430` ở dòng 11 so với `12.069 ms`, `recall = 0.9137` ở dòng 10) vì cho phép pgvector nới điều kiện thứ tự khoảng cách chặt để mở rộng đồ thị nhanh hơn. Đổi lại, kết quả trả về từ bước quét index không còn đảm bảo sắp xếp đúng theo khoảng cách, nên bắt buộc phải bọc trong CTE `MATERIALIZED` và `ORDER BY` lại ở truy vấn ngoài; nếu quên sẽ trả về sai thứ tự top-k và làm méo trọng số $1/(d+0.001)$.
- **C4.** Kết quả `leak` (`results/leak-20261207-174624.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| `analyst + SET LOCAL branch` (dòng 1–9) | 1864 | 0 | Đường an toàn: chỉ thấy đúng chi nhánh 18 |
| `analyst, quên đặt branch` (dòng 10–17) | 0 | 0 | Fail-closed: thiếu ngữ cảnh thì trả 0 dòng |
| `pool: request trước SET (session), request sau quên` (dòng 18–25) | 17605 | 17605 | Rò chéo chi nhánh qua session state còn sót trên pool |
| `view của superuser (security_invoker=false)` (dòng 26–33) | 180000 | 178136 | View chạy bằng quyền owner (superuser) bỏ qua RLS |
| `view security_invoker=true` (dòng 34–41) | 1864 | 0 | Sửa: view chạy bằng quyền người gọi nên giữ được RLS |
| `hàm SECURITY DEFINER (top-k)` (dòng 42–49) | 10 | 8 | Hàm chạy bằng quyền owner trả về top-k toàn ngân hàng |
| `hàm SECURITY INVOKER (top-k)` (dòng 50–57) | 2 | 0 | Sửa: chạy bằng quyền người gọi, giữ được RLS |
| `role BYPASSRLS (etl_job)` (dòng 58–65) | 180000 | 178136 | Đúng thiết kế cho ETL, bắt buộc kiểm toán chặt |

  Cách sửa và kiểm thử CI cho 4 đường lách (`docs/GUIDE.md` mục 2.4):
  1. *Connection pool*: Luôn dùng `SET LOCAL app.branch_id` hoặc `set_config(..., true)` trong transaction và cấu hình `DISCARD ALL` / `RESET app.branch_id` khi trả connection. CI test: mở 1 connection trên pool, chạy `SET app.branch_id = '1'`, giả lập request kế tiếp không `SET` và assert `SELECT count(*) FROM tx_branch = 0`.
  2. *View thường*: Mọi view trên bảng có RLS phải tạo với `WITH (security_invoker = true)` và không cấp sở hữu superuser tuỳ tiện. CI test: quét `pg_views`/`pg_class` (`reloptions` chứa `security_invoker=true`) và chạy truy vấn `SELECT` bằng role `analyst` qua view để assert `foreign_rows = 0`.
  3. *Hàm `SECURITY DEFINER`*: Dùng mặc định `SECURITY INVOKER` (hoặc nếu buộc phải `DEFINER`, tự kiểm tra quyền và lọc `branch_id` bên trong). CI test: truy vấn `pg_proc` kiểm tra `prosecdef = false` trên mọi hàm chạm `tx_branch`, đồng thời gọi thử hàm dưới role `analyst` cho nhánh 18 để assert `foreign_rows = 0`.
  4. *Role `BYPASSRLS` / `superuser`*: Ứng dụng tuyệt đối chạy bằng role thường (`NOBYPASSRLS`), chỉ cấp `BYPASSRLS` cho role ETL trong allowlist. CI test: truy vấn `pg_roles WHERE rolbypassrls OR rolsuper` và fail build nếu xuất hiện role ngoài allowlist.
- **C5.** Trên Qdrant (`results/branch.csv` dòng 8, 15, 22; `vlab/txstore.py` dòng 253, 319–328 với `QD_FULL_SCAN_KB = 100` ≈ 2 560 vector): ở chi nhánh 1 (17 605 điểm > 2 560), Qdrant chạy `filtered HNSW` (`recall = 0.9933`); ở chi nhánh 18 (1 864 điểm) và 95 (358 điểm < 2 560), Qdrant tự chuyển sang `payload-index scan (exact)` (`recall = 1.0`). Cơ chế `full_scan_threshold` này trùng khớp hoàn toàn với luật chọn đường theo kích thước chi nhánh đề xuất ở C2. Vì Qdrant không có RLS, bắt buộc phải đặt một API Gateway/Query Proxy trung gian làm điểm truy cập duy nhất: giải mã JWT đã ký, trích xuất `branch_id` claim và tự động chèn `must: [branch_id == claim]` (fail-closed nếu thiếu claim), không nhận `branch_id` từ client body; cái giá phải trả là thêm 1 hop mạng/độ trễ nhỏ, chi phí vận hành/bảo mật gateway và rủi ro bypass nếu mở nhầm port nội bộ của Qdrant.

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`, dòng 3) và `results/race-2A202603535-qd-int8-20261207-225210.json`:
- `team`: `2A202603535`, `engine`: `qd-int8`, `opt`: `""`, `set`: `ef=32`, **`score` / `QPS`: `1502.2`**, `p99_ms`: `21.49 ms`, `recall`: `0.9024`, `ghosts`: `0`, `errors`: `0`, `slo_met`: `True`.

`insert_lag_p99_s`: `1.215 s` · `erasure_lag_p99_s`: `1.098 s` · `write_ratio`: `0.996` (lưu ý: `2995/3000` insert và `239/240` erasure kịp trong 60 s).

Năm câu giải thích:
1. Từ Phần A3 (`results/ramp.csv` dòng 13), Postgres `pg-hnsw` ở `conc = 16` bị bão hoà tại 2 core (`1083.3 QPS`) với `p99_ms = 26.36 ms` > 25 ms ngay cả khi chưa có ghi/xoá, nên không thể đạt SLO trong cuộc đua 16 client.
2. Khi chạy thử `churn` có ghi/xoá song song trên `pg-hnsw` (`results/churn-pg-hnsw-20261207-211925.json` với `ef_search=20` và `212114.json` với `ef_search=40`), lock ghi và cập nhật đồ thị HNSW trên Postgres đẩy `insert_lag_p99_s` lên `10.554 s` và `47.206 s`, trượt xa trần 2 s.
3. Trong Phần B1 (`results/sweep.csv` dòng 16), `qd-int8` ở `ef=32` đạt đường cong Pareto vượt trội nhất (`1828.0 QPS`, `p99_ms = 6.5 ms` ở 8 client, `recall = 0.9037` ≥ 0,90) và chỉ dùng `660.9 MB` RAM nhờ lượng tử hoá int8 + rescore trên vector gốc.
4. Lần chạy race đầu tiên với `ef=16` (`results/leaderboard.csv` dòng 2) đạt `2056.2 QPS` và `p99_ms = 19.28 ms` nhưng trượt vì `recall = 0.8525 < 0.90`; chuyển sang `ef=32` (`results/race-2A202603535-qd-int8-20261207-225210.json`) đạt đủ cả 6 kiểm tra SLO (`recall = 0.9024`, `p99_ms = 21.49 ms ≤ 25 ms`, `insert_lag_p99_s = 1.215 s ≤ 2 s`, `ghost_hits = 0`, `write_ratio = 0.996`).
5. Ngoài ra ở Phần C (`results/branch.csv` dòng 8, 15, 22), Qdrant tự động chuyển giữa filtered HNSW và exact payload-index scan nhờ `full_scan_threshold`, giữ `recall ≥ 0.9933` và `p99 ≤ 6.779 ms` trên mọi quy mô chi nhánh mà không gặp lỗi thiếu dòng như RLS + post-filter của pgvector.

## Phần E: memo kiến trúc cho hội đồng rủi ro

**Kiến trúc đề xuất: Kết hợp (PostgreSQL làm kho gốc giao dịch & lineage + Qdrant `qd-int8` làm tầng tra cứu vector nóng).**

1. **Số đo:** Tại cấu hình chọn (`qd-int8`, `ef=32`), hệ thống đạt `1502.2 QPS` với `p99 = 21.49 ms` (≤ 25 ms) và `recall = 0.9024` dưới tải 16 client + ghi/xoá đồng thời (`results/leaderboard.csv` dòng 3). Trên đường cong tĩnh 8 client (`results/sweep.csv` dòng 16), `qd-int8` đạt `1828.0 QPS` (`recall = 0.9037`). Trên PaySim, ANN giữ `catch@1% = 0.8889` ở `ef_search=40` (`results/fraud.csv` dòng 6, sát exact `0.8915`). Ở chi nhánh 1% (`results/branch.csv` dòng 15), Qdrant đạt `fill = 1.0`, `recall = 1.0`, `p99 = 6.129 ms`.
2. **Cô lập chi nhánh:** PostgreSQL áp dụng RLS (`ENABLE` + `FORCE ROW LEVEL SECURITY` theo `app.branch_id`, fail-closed) và đã kiểm thử đủ 8 phép đo/4 đường lách ở `results/leak-20261207-174624.json` (connection pool `SET LOCAL`, view `security_invoker=true`, hàm `SECURITY INVOKER`, kiểm toán role `BYPASSRLS`). Vì Qdrant không có RLS nội tại, mọi truy vấn phải đi qua API Gateway xác thực JWT và ép filter `branch_id` từ token claim. Rủi ro còn lại: sai sót cấu hình Gateway hoặc lộ port nội bộ Qdrant sẽ làm mất cô lập chi nhánh.
3. **Dữ liệu nhạy cảm và quyền xoá:** Theo **Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15** và **Nghị định 356/2025/NĐ-CP** (hiệu lực từ 01/01/2026, thay thế NĐ 13/2023 đã hết hiệu lực tại Điều 42 NĐ 356), thông tin thẻ và lịch sử giao dịch là **dữ liệu nhạy cảm** (NĐ 356, Điều 4 khoản 1 điểm k), bắt buộc phân quyền chặt, mã hoá/bảo mật và ghi log xử lý (NĐ 356 Điều 4 khoản 2, Điều 8; Luật 91 Điều 27, Điều 30). Quyền yêu cầu xoá (Luật 91 Điều 4 khoản 1 điểm d, Điều 14 khoản 1) có thời hạn phản hồi 2 ngày làm việc và xử lý trong **20 ngày** (NĐ 356 Điều 5 khoản 4). Hệ thống dùng bảng lineage `customer_id → vector_id` để xoá triệt để trên cả Postgres và Qdrant với `erasure_lag_p99_s = 1.098 s` (`ghost_hits = 0`), nên nút thắt nằm ở **quy trình xác minh/phê duyệt**, không phải kỹ thuật. Tuy nhiên, `DELETE` chỉ gắn cờ chết (`dead_rows` trong Postgres cần `VACUUM`, tốn `14.72–43.72 s` ở `results/churn-pg-hnsw-*.json`, hoặc optimizer compaction trên Qdrant mới xoá vật lý khỏi đĩa); để đạt chuẩn xoá an toàn không khôi phục trái phép (Luật 91 Điều 14 khoản 3), cần kết hợp **mã hoá đĩa (crypto-shredding) + ép compaction/VACUUM định kỳ**. Do embedding vẫn có khả năng suy ngược hoặc gắn với `customer_id` (Luật 91 Điều 2 khoản 1, Điều 12 khoản 1), không mặc định là đã khử nhận dạng. Khi phải giữ hồ sơ theo ngoại lệ phòng chống tội phạm/pháp luật chuyên ngành (Luật 91 Điều 14 khoản 2, Điều 19 khoản 1 điểm b), phải thông báo chủ thể (Điều 14 khoản 5), tách vector khỏi index tra cứu nóng sang kho lưu trữ lạnh cô lập quyền truy cập.
4. **Vận hành theo TT 09/2020/TT-NHNN** *(lưu ý: cần pháp chế kiểm tra văn bản sửa đổi sau 2020)*: Luồng phê duyệt thẻ chạy 24/7 (và có thể > 10 triệu khách) thuộc tối thiểu **cấp độ 3–4** (Điều 5 khoản 4c, 5b, 7). Vector giao dịch thuộc thông tin cá nhân/hạn chế tiếp cận (Điều 4 khoản 3–4), phải mã hoá khi lưu/truyền và có giải pháp chống thất thoát (Điều 8 khoản 3–4). Vận hành tách biệt môi trường prod–dev, ghi nhận/kiểm soát thay đổi và rà soát an toàn định kỳ (Điều 20, 37, 41, 42); sao lưu tự động 24h, chuyển offsite ngày làm việc kế tiếp, diễn tập khôi phục hàng năm và DR thay thế trong ≤ 4 giờ (Điều 22, 49–52); lưu log tập trung ≥ 3 tháng trực tuyến và ≥ 1 năm sao lưu, đồng bộ thời gian, cấm admin tự sửa log (Điều 26); tài khoản cá nhân định danh, quản trị qua máy trung gian có MFA, tài khoản dịch vụ gắn người chịu trách nhiệm (Điều 28, 30; NĐ 356 Điều 9). Việc thêm Qdrant làm hệ thống thứ hai buộc ngân hàng nhân đôi kiểm toán cấu hình, backup, DR, phân quyền Gateway và quét lỗ hổng cho Qdrant ngang chuẩn Postgres.
5. **Rollback:** Giữ index/collection phiên bản cũ song song (blue-green collection alias trên Qdrant hoặc feature flag bỏ qua điểm vector). Nếu `catch@1%` tụt sau triển khai, chuyển alias hoặc tắt bước tra vector qua feature flag trong **< 1 phút** để luồng phê duyệt rơi về rule engine + mô hình ML gốc; khôi phục toàn bộ index cũ mất **< 5 phút** (đáp ứng Điều 41 TT 09/2020).
6. **Giới hạn của bằng chứng:** (i) PaySim là dữ liệu mô phỏng mobile money; (ii) Cohere 100K là vector văn bản Wikipedia chỉ làm proxy độ khó, không mang phân phối giao dịch thật; (iii) bài đo tải dùng mô hình closed-loop nên đánh giá thấp độ trễ đuôi thực tế (open-loop) do coordinated omission; (iv) tập 100K vector nằm gọn trong RAM container, chưa phản ánh áp lực I/O đĩa ở quy mô hàng chục/trăm triệu giao dịch thật.

## Ghi chú dùng AI

Công cụ đã dùng: Antigravity (trợ lý AI lập trình) để giải thích khái niệm, rà soát khung pháp lý trong `docs/LEGAL_NOTES.md`, tổng hợp bảng số liệu từ các tệp CSV/JSON trong `results/` và chuẩn hoá diễn đạt cho `submission/REPORT.md`. Toàn bộ các lệnh đo đạc (`fraud`, `ramp`, `sweep`, `branch`, `leak`, `churn`, `race`, `plot`) đều do tôi tự chạy trên máy cá nhân với Docker `compose.small.yaml`, đồng thời tự đối chiếu từng con số trong báo cáo khớp với `results/` và kiểm tra hợp lệ qua `labkit`.
