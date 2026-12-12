# Báo cáo cá nhân · Day26 Release gate — DaoVuMinhKhanh-2A202603878

> Mọi nhận định dưới đây dẫn bằng chứng từ chính lần chạy của tôi: trace id, version/digest, metric trong `submission/reports/`, dòng trong `release/audit_log.jsonl`. Giờ ghi theo GMT+7 (audit lưu UTC, +7 giờ).

## 1. Thông tin

- Họ tên: Đào Vũ Minh Khánh
- MSSV (trùng `student.yaml`): 2A202603878
- Email: daovuminhkhanh@gmail.com
- Link repository: https://github.com/iamdvmk/K5-Track2-DAY26-DaoVuMinhKhanh-2A202603878-LLMOps-AgentOps-Release-Observability
- Dataset version (in ra khi chạy `eval`): `ds-b33356af54` (20 ticket, trong đó có ticket cần `lookup_order`)
- Hệ điều hành / Python: Windows 11 / Python 3.11 (cài song song với 3.13, venv tạo bằng `py -3.11 -m venv .venv`)

## 2. CP1 — Trace agent ADK

| Example | Trace id | Ảnh | Điểm cần thấy |
|---|---|---|---|
| 1 — Hello agent + tool | `4e69dd4af5301338120dd64dba0c9e4a` | `cp1-example1-tool.png` | `agent_run [hello_agent]` → `call_llm` → **`say_hello`** → `call_llm`; session `demo-session` |
| 2 — Named trace | `1fc37357a3b33c2f8092dbdf5a5f7a42` | `cp1-hello-agent-request.png` | tên `hello-agent-request`, tag `google-adk`, `cookbook`, metadata `example: "named-trace"` |
| 3 — Pipeline | `b2dcc08cbc93a8752a9a0f0d0ce13b5d` | `cp1-research-pipeline.png` | `invoke_workflow research_pipeline` → `agent_run [researcher]` (3.88s) → `agent_run [writer]` (33.64s); `call_llm` của researcher: prompt 20 / completion 314 (253 reasoning) / total 334 token |
| 4 — Score | `c5ba1362002e9a55725055f37ada2a4b` | `cp1-adk-request-score.png` | span `adk-request`, score `user-feedback = 1.00`, comment "The answer was helpful." |

- `writer` tóm tắt đúng 2 ý `researcher` tìm được, vì `researcher` ghi kết quả vào session state qua `output_key="research_findings"`, còn instruction của `writer` đọc lại bằng placeholder `{research_findings}`. Pipeline nối bằng `Workflow(edges=[("START", researcher, writer)])`.
- **Vì sao Example 2 phải dùng `run_async()`:** `propagate_attributes(...)` gắn trace name, tag và metadata vào OTel context hiện tại. Context này là `contextvars`, chỉ sống trong luồng/event loop đang chạy khối `with`. `runner.run()` (sync) chạy agent trong một thread/event loop riêng, nên span sinh ra ở đó không kế thừa context. `run_async()` chạy trên cùng event loop, nên span con nhận đúng attributes. Bằng chứng: hai trace dùng cùng agent và cùng input `hi`. Trace `4e69dd4a…` chạy bằng `run()` **không có tên trace, không có tag**. Trace `1fc37357…` chạy bằng `run_async()` trong `propagate_attributes` thì có đủ `langfuse.trace.name = hello-agent-request`, 2 tag và metadata `example`.

## 3. CP2 — Release unit và baseline

- **Digest của v1:** `sha256:417e8368e80dc27a` (`release/registry.json`, version 1, nhãn `production` lúc bootstrap).
- **Trường nào nằm trong digest, trường nào không, vì sao:** digest chỉ băm `model`, `params`, `prompt`, `tools` (chuẩn hóa JSON `sort_keys=True`, separators cố định, giữ Unicode, rồi lấy 16 ký tự hex đầu của SHA-256). Đây là các trường quyết định hành vi: đổi bất kỳ trường nào thì output có thể đổi. `name`, `description`, `commit_message` chỉ là mô tả. Nếu đưa chúng vào digest thì sửa một chữ chú thích cũng sinh "version mới", và digest mất ý nghĩa "cùng hash là cùng hành vi". Vì sort key ở mọi cấp, đổi thứ tự key trong `params` không đổi digest.
- **Metric baseline v1** (`submission/reports/eval-v1-417e8368.json`, có trace, version Langfuse `v1-417e8368`):

| score | category | priority | escalate | json_valid | tool_error | p95 | cost/item |
|---|---|---|---|---|---|---|---|
| 66.7% | 85.0% | 65.0% | **50.0%** | 95.0% | 0.0% | 1056 ms | $0.000064 |

- **Field yếu nhất: `escalate` (50%, sai 10/20 ticket).** Prompt v1 chỉ ghi "escalate là true hoặc false", không có tiêu chí khi nào phải chuyển cấp. Hai trace minh họa (ảnh `cp2-trace-T030.png`, `cp2-trace-T046.png`, lọc theo version tại `cp2-langfuse-filter-v1.png`):
  - `5c6bfbdad7ca254689a6d00c9b21814c`, **T030**: màn hình 27 inch vỡ, đơn 11.500.000 đồng. Output `hang_hong / P1 / escalate: false`, `field_accuracy = 0.67`.
  - `3500a69b87f0d98978781422c4c6dcec`, **T046**: trễ 7 ngày, khách doanh nghiệp hạng VIP. Output `giao_tre / P1 / escalate: false`, `field_accuracy = 0.67`.

  Cả hai đã được xếp **đúng P1** nhưng vẫn không escalate, tức model không gắn escalate với mức nghiêm trọng. Field yếu thứ hai là `priority` (65%). Riêng T049 hỏng JSON (`"priority": P3"`, thiếu dấu ngoặc kép), nên `json_valid` chỉ đạt 95%.
- **Khi sửa `v1.yaml` sau khi đã đăng ký** (ảnh `cp2-tamper-v1.png`): tôi sửa tạm `temperature: 0.2 → 0.3` rồi chạy `eval --label production`. CLI dừng với thông báo digest `sha256:f749318531a3be89` khác `sha256:417e8368e80dc27a` trong registry, "Version là bất biến". Sau đó tôi hoàn tác bằng `git checkout release/bundles/v1.yaml`. Như vậy là đúng: nếu cho phép sửa tại chỗ thì nhãn "v1" sẽ trỏ tới thứ khác với thứ đã được eval và đã chạy production, và rollback về v1 không còn khôi phục đúng hành vi cũ. Muốn thay đổi thì phải tạo bundle mới; version bất biến, chỉ nhãn `production` di động.

## 4. CP3 — Eval gate

- **Lần INCONCLUSIVE** (`submission/evidence/cp3-gate-inconclusive.txt`):
  - Lệnh: `eval --bundle release/bundles/v1.yaml --limit 10 --out submission/reports/eval-v1-limit10.json`, rồi `gate --baseline eval-v1-417e8368.json --candidate eval-v1-limit10.json`.
  - Kết quả: `INCONCLUSIVE` (exit code 2), lý do `candidate: n=10 < min_samples=15`. Gate không tạo check chất lượng nào.
  - Đáng chú ý: đây chính là v1 (cùng digest), nhưng trên 10 ticket thì score là 63.3% (cat 80 / pri 70 / esc 40) thay vì 66.7%. Mẫu nhỏ làm metric dao động dù bundle không đổi.
- **Lần thử với bundle `scratch/`** (`scratch/v1-temp.yaml`, `cp3-gate-temp07.txt`):
  - Bản sao v1 với `temperature: 0.7`, digest `sha256:6def21dee4a79b1e`. Lệnh: `eval --bundle scratch/v1-temp.yaml`, rồi `gate --baseline eval-v1-417e8368.json --candidate eval-v1-temp-6def21de.json`.
  - Kết quả **FAIL** (exit 1). `json_valid_rate` 0.95 ≥ 0.95 OK, `tool_error_rate` 0.0 OK, **`score_drop` 0.05 > 0.02 hỏng**, `p95_latency_ratio` 1.00 OK, `cost_ratio` 1.00 OK.
  - Score giảm từ 66.7% xuống 61.7% (category 85% → 75%, escalate 50% → 45%). Ở T030 và T046 bản 0.7 cho output giống v1, nên khác biệt nằm ở các ticket khác.
- **INCONCLUSIVE khác FAIL thế nào:** FAIL là "đủ bằng chứng và thấy xấu". INCONCLUSIVE là "chưa đủ bằng chứng để kết luận". Vì vậy `decide` kiểm tra bằng chứng trước cho cả baseline lẫn candidate (đủ metric, `n ≥ 15`, `judge_coverage ≥ 0.9`, baseline p95/cost > 0), và INCONCLUSIVE được ưu tiên hơn FAIL. Không được coi INCONCLUSIVE là PASS: nếu thế, ai muốn lách gate chỉ cần chạy ít mẫu hoặc để judge chưa chấm xong. Gate phải fail-closed. Số liệu của tôi cho thấy rõ rủi ro: cùng v1 mà 10 ticket cho 63.3% còn 20 ticket cho 66.7%, chênh 3.4 điểm, lớn hơn ngưỡng `score_drop` 2 điểm, hoàn toàn do mẫu.
- **Vì sao `score_drop` so với baseline:** bản temperature 0.7 qua hết mọi ngưỡng tuyệt đối (JSON 95%, tool error 0%). Nếu policy chỉ có kiểu "score ≥ 60%" thì 61.7% vẫn được promote, dù so với production đang chạy, chất lượng tụt 5 điểm và category tụt 10 điểm. Đây đúng là kịch bản "đổi temperature lúc 23h" trong đề. So với baseline thì bắt được regression ở bất kỳ mặt bằng điểm nào; ngưỡng tuyệt đối chỉ bắt được khi mọi thứ đã rất tệ.

## 5. CP4 — Candidate và phát hành

- **Sửa gì trong `v2.yaml`, nhắm vào điểm yếu nào ở CP2** (digest `sha256:e3738b12170920b6`, vẫn `logix-mini`, `temperature 0.2`, `max_tokens 256`, tool schema giữ `order_id`):
  1. Thêm **luật escalate có điều kiện** ("escalate = true khi …"), nhắm trực tiếp vào field yếu nhất (50%) và lỗi ở T030/T046. Luật rút ra từ chính các ticket: trễ nhiều ngày, hàng hỏng giá trị cao, khách VIP/doanh nghiệp, dọa khiếu nại. Những ca này là P1 và cần chuyển cấp.
  2. Thêm **luật P1/P2/P3** mỗi mức một dòng có tiêu chí cụ thể, nhắm vào field yếu thứ hai (priority 65%).
  3. Thêm một **ví dụ** input → JSON và giữ câu "Chỉ trả về JSON hợp lệ", để không làm tụt `json_valid` (đang đúng bằng ngưỡng 0.95).
- **Metric v1 → v2** (release `rel-eab73f31cd`, cùng dataset `ds-b33356af54`):

| Metric | v1 | v2 |
|---|---|---|
| score | 66.7% | **93.3%** |
| category / priority / escalate | 85.0% / 65.0% / 50.0% | 95.0% / 95.0% / **90.0%** |
| json_valid / tool_error | 95.0% / 0.0% | 95.0% / 0.0% |
| p95 latency | 1056 ms | 1125 ms |
| cost / item | $0.000064 | $0.000091 |

- **Đánh đổi cost/latency so với policy:** prompt dài hơn nên cost/item tăng ×**1.42** (giới hạn `cost_ratio_max` 2.0) và p95 tăng ×**1.066** (giới hạn `p95_latency_ratio_max` 1.3). Cả hai còn dư địa. Tôi giữ `logix-mini` thay vì nâng model: cùng đích cải thiện chất lượng, nhưng đổi prompt rẻ hơn nhiều (ở CP5, nâng lên `logix-pro` làm cost tăng ×16.6).
- **Release `paused` và `promoted`:**
  - `rel-ecae34308e` (17:37:20), `--judge-timeout 0.3`: `INCONCLUSIVE → paused`. Lý do là `judge_coverage = 0.70 < 0.9` ở cả baseline và candidate. Production giữ v1. Evidence: `submission/reports/rel-ecae34308e-{baseline,candidate,gate}.json`, log `cp4-release-paused.txt`. Đáng chú ý: candidate trong lần này có score 97.6% trên 14 ticket đã chấm, trông rất đẹp nhưng gate vẫn không cho đi vì thiếu bằng chứng.
  - `rel-eab73f31cd` (17:37:27): `PASS → promoted`, production chuyển sang v2. Evidence: `submission/reports/rel-eab73f31cd-{baseline,candidate,gate}.json`, log `cp4-release-promoted.txt`, `cp4-status.txt`.
- **Link PR có check `eval-gate` xanh:** PR #2 `cp4-v2 → main` — https://github.com/iamdvmk/K5-Track2-DAY26-DaoVuMinhKhanh-2A202603878-LLMOps-AgentOps-Release-Observability/pull/2 (ảnh `cp4-pr-check-green.png`, log gate `cp4-actions-log.png`).
- **So sánh trace v1 và v2 trên cùng ticket** (release `rel-eab73f31cd`, ảnh `cp4-langfuse-v1-vs-v2-T030.png`):

| Ticket | v1 (`v1-417e8368`) | v2 (`cand-e3738b12`) |
|---|---|---|
| T030 | `0ada6749477184b7bd8721ea17b57d3b`: `P1, escalate: false`, field_accuracy 0.67 | `9e28b225852a0df30e4cc798342c328e`: `P1, escalate: true`, field_accuracy 1.00 |
| T046 | `9ad787265423f3267e308f58a8f20708`: `P1, escalate: false` | `042d24e3aed8a05792368fe35ee78922`: `P1, escalate: true` |

## 6. CP5 — Báo cáo sự cố hotfix

- **Timeline** (12/12/2026, GMT+7):

| Giờ | Sự kiện | Release id |
|---|---|---|
| ~17:45 | `make-fault` sinh `v3-hotfix.yaml`, commit message của đồng nghiệp: "Nâng model để tăng chất lượng phân loại", digest `sha256:a3914b046184b77c`. Mở PR #3 → check `eval-gate` **đỏ** | — |
| 17:46:49 | `release` v3 → gate **FAIL** → **blocked**, production giữ v2 | `rel-65f52c1302` |
| — | Điều tra: `diff` v2/v3, report gate, trace Langfuse | — |
| 17:47:50 | Sales ép lên → override `emergency-promotion-v1`, ticket `INC-2612` → **override-promoted**, production = v3 | `rel-595bb6e122` |
| ~17:48 | `eval --label production` → quan sát regression cost/latency trên Langfuse (`eval-v3-hotfix-a3914b04.json`) | — |
| 17:48:13 | `rollback --to-version 2 --ticket INC-2612` → **rolled-back**, production = v2 | `rel-f6d66e68ac` |

- **Thay đổi trong hotfix** (`cp5-diff.txt`): chỉ một trường pinned khác, `model: "logix-mini" → "logix-pro"`. Prompt, params và tools giữ nguyên.
- **Nguyên nhân gốc và chuỗi bằng chứng:**
  1. *Trường bị đổi:* `model` đổi sang `logix-pro`, model lớn hơn, giá token cao hơn nhiều và chậm hơn.
  2. *Biểu hiện trong trace*, so trên cùng ticket, release `rel-65f52c1302`, v2 (`v2-e3738b12`) với v3 (`cand-a3914b04`). Ảnh `cp5-trace-1.png`, `cp5-trace-2.png`:

     | Ticket | v2 trace | v3 trace | latency v2 → v3 | cost v2 → v3 |
     |---|---|---|---|---|
     | T030 | `6643c76c56a25b8274da2cd1cd66ecb2` | `bd14f41dbf15deb70163fb4fd3377b03` | 878.5 → 1733.5 ms | $0.000091 → $0.001510 |
     | T046 | `a034deeeb09ae39d812f8f4df2a9540b` | `0614556b04ddcab48b68b7764d4551f5` | 1046.2 → 1903.2 ms | $0.000092 → $0.001535 |

     Output của hai bản giống nhau (đều `P1, escalate: true`). Lỗi **không nằm ở chất lượng** mà ở chi phí và độ trễ: mỗi ticket đắt hơn khoảng 16.5 lần và chậm hơn khoảng 0.86 giây.
  3. *Check gate hỏng* (`submission/reports/rel-65f52c1302-gate.json`):
     - **`cost_ratio` = 16.58**, ngưỡng ≤ 2.0, vượt 8.3 lần ngưỡng.
     - **`p95_latency_ratio` = 1.759** (1980 / 1125 ms), ngưỡng ≤ 1.3.
     - Các check còn lại đều đạt: `score_drop` = −0.0167 (v3 còn **tốt hơn** 1.7 điểm), `json_valid` 0.95, `tool_error` 0.

  Kết luận: commit message "nâng model để tăng chất lượng" nói đúng một nửa (escalate 90% → 95%). Nhưng đổi lại 1.7 điểm chất lượng thì tổng chi phí trên 20 ticket tăng từ $0.0018 lên $0.0302, và p95 vượt SLO latency. Đọc message hay review code không thấy được điều này; chỉ eval so với baseline mới lộ ra.
- **Nếu policy chỉ có ngưỡng tuyệt đối:** lỗi này **không bị bắt**. Cả 2 check tuyệt đối đều đạt (`json_valid_rate` 0.95 ≥ 0.95, `tool_error_rate` 0.0 ≤ 0.05), và score 95% còn cao hơn production. Chỉ hai check **tương đối so với baseline** (`cost_ratio` 16.58, `p95_latency_ratio` 1.759) mới chặn được. Một policy chỉ nhìn chất lượng tuyệt đối thậm chí sẽ coi hotfix này là cải tiến.
- **Override:** `--override emergency-promotion-v1 --reason "Sales yeu cau len ngay toi nay, chap nhan rui ro chi phi" --ticket INC-2612`. Audit `rel-595bb6e122` ghi lại `decision: FAIL`, `action: override-promoted`, toàn bộ `override` {name, reason, ticket} và `actor`. Override nên được kiểm soát như sau:
  - Chỉ chấp nhận tên có trong `allowed_overrides` của policy, bắt buộc reason và ticket không rỗng. Code `decide_and_record` của tôi kiểm tra điều này **trước** khi register hay dời nhãn, nên override sai không để lại thay đổi nửa chừng và không ghi audit.
  - Đề xuất thêm: cần người thứ hai duyệt (actor phải khác người đẩy hotfix); override có thời hạn, ví dụ tự rollback hoặc cảnh báo sau N giờ nếu chưa có bản sửa; bắt buộc một lần `eval --label production` ngay sau override; cảnh báo khi cost/ngày vượt ngân sách.
- **Rollback:** `python src/run.py rollback --to-version 2 --reason "v3 vuot ngan sach cost x16 va latency x1.76" --ticket INC-2612`. Từ lúc override đến lúc production về v2 chỉ mất **23 giây** (audit 17:47:50 → 17:48:13). Rollback nhanh vì nó chỉ **dời nhãn `production`** trong registry về version 2. Version này bất biến, digest `e3738b12…` đã được eval và đã chạy trước đó. Không build, không deploy lại, không chạy eval. Rollback code thì phải revert commit, chạy CI, build, deploy, và còn rủi ro revert không khớp đúng trạng thái cũ. Thứ cần để rollback: biết version ổn định gần nhất (registry, `label_history`), reason và ticket để lưu vết.
- **Phòng ngừa:**
  - Giữ eval gate bắt buộc trên PR (branch protection: check `eval-gate` phải xanh mới merge).
  - Thêm ngưỡng ngân sách tuyệt đối cho cost/ngày bên cạnh `cost_ratio`, và cảnh báo trên Langfuse theo version khi cost hoặc latency vượt ngưỡng.
  - Mọi thay đổi `model` phải kèm phân tích chi phí trong mô tả PR.
  - Override cần 2 người duyệt và tự hết hạn.
  - Sai sót quy trình: PR #3 hiện bị GitHub đánh dấu Merged dù check đỏ. Tôi không bấm Merge. Sau khi chạy xong CP5 trên nhánh cp5-hotfix, tôi git merge cp5-hotfix cục bộ rồi push main để lưu v3-hotfix.yaml, registry và audit, trong khi PR #3 vẫn đang mở. GitHub thấy commit b130892 đã nằm trong main nên tự chuyển PR sang Merged (trang PR ghi "1 check failed" ngay cạnh sự kiện merge). Production không bị ảnh hưởng: việc phát hành do nhãn registry quyết định, không do file nằm trên nhánh; v3 chỉ lên production qua override INC-2612 và đã rollback, registry.json cuối cùng có production = 2. Sự cố này cho thấy repo chưa bật branch protection: nếu main yêu cầu check eval-gate xanh và cấm push trực tiếp, cả nút Merge lẫn việc push commit có check đỏ đều bị chặn. Đề xuất: bật branch protection (required status check eval-gate, cấm push thẳng vào main); lưu bundle bị chặn qua một PR riêng chỉ chứa registry/audit, không chứa commit của PR lỗi; luôn đóng PR bị chặn trước khi đụng tới main.
- **Link PR có check `eval-gate` đỏ:** PR #3 `cp5-hotfix → main` — https://github.com/iamdvmk/K5-Track2-DAY26-DaoVuMinhKhanh-2A202603878-LLMOps-AgentOps-Release-Observability/pull/3 (ảnh `cp5-pr-check-red.png`, log `cp5-actions-log.png`).

## 7. Bonus (bỏ trống nếu không làm)

- B1 — Canary:
- B2 — Drift:

## 8. Khó khăn và cách xử lý

- **Máy có Python 3.13, đề khuyến nghị 3.11:** cài thêm 3.11 song song, tạo venv bằng `py -3.11 -m venv .venv`, kiểm tra `python --version` trong venv.
- **Metadata `example = named-trace` không thấy ở chế độ Formatted (CP1):** `propagate_attributes` gửi metadata dưới dạng attribute `langfuse.trace.metadata.example`, và Langfuse hiển thị thành key `example`. Chuyển tab Metadata sang **Raw** thì thấy ở đầu Custom Metadata.
- **Suýt ghi đè report baseline (CP3):** `eval --bundle release/bundles/v1.yaml --limit 10` mặc định ghi vào cùng tên file `eval-v1-417e8368.json` với baseline đầy đủ. Tôi thêm `--out submission/reports/eval-v1-limit10.json` để giữ baseline 20 ticket.
- **Lỗi font tiếng Việt trong log (`vi phß║ím`):** PowerShell giải mã output của Python bằng code page của console. Tôi đặt `$env:PYTHONIOENCODING="utf-8"` và `[Console]::OutputEncoding=[Text.Encoding]::UTF8` rồi tạo lại log bằng `Out-File -Encoding utf8`.
- **CI xanh nhưng gate không chạy (CP4):** run trên PR #1 in "PR không thêm/sửa bundle nào -> bỏ qua gate". Nguyên nhân: job được chạy lại sau khi PR #1 đã merge, lúc đó `main` đã chứa `v2.yaml` nên `git diff origin/main...HEAD` rỗng. Tôi mở PR #2 sửa `v2.yaml` (diff-filter `M`), mở log để xác nhận có group `gate release/bundles/v2.yaml` và `PASS`, rồi mới merge. Bài học: check xanh chưa đủ, phải đọc log để chắc gate thực sự chạy.

## 9. Tự đánh giá

| Tiêu chí | Tự chấm | Căn cứ |
|---|---:|---|
| C1 — Trace ADK | 10/10 | Đủ 4 trace đúng yêu cầu; giải thích `run_async` bằng cặp trace `4e69dd4a…` / `1fc37357…` |
| C2 — Release unit | 15/15 | Test digest pass; report v1 có trace; field yếu nhất escalate với 2 trace; thử sửa v1.yaml bị chặn |
| C3 — Eval gate | 23–25/25 | Test công khai pass (test ẩn chưa biết); có INCONCLUSIVE và FAIL tự tạo, log khớp report |
| C4 — Phát hành | 18–20/20 | v2 PASS, escalate 50% → 90%; audit paused → promoted; PR #2 check xanh có log gate |
| C5 — Sự cố | 18–20/20 | BLOCKED, PR đỏ, nguyên nhân gốc = model, dẫn diff + 2 check hỏng + 2 cặp trace; production cuối = v2 |
| C6 — Báo cáo | 9–10/10 | Đúng tên repo/file, đủ JSON |
| **Tổng** | **~93–100** | |

- Điều học được nhiều nhất: "đủ tốt" không phải câu hỏi duy nhất của release. Hotfix v3 có chất lượng **cao hơn** production nhưng vẫn phải bị chặn, vì cost tăng ×16.6 và latency ×1.76. Gate đáng tin là gate so với baseline, đòi đủ bằng chứng (INCONCLUSIVE ≠ PASS), và đi kèm audit + registry để rollback bằng một lệnh dời nhãn trong vài giây.

## 10. Tài liệu tham khảo

- Tài liệu đã dùng: README, CHECKPOINTS, RULES, RUBRIC của đề; slide Day26 (§1–§5); Langfuse Cookbook "Observability for Google ADK"; mã nguồn `google/adk-python` (sample `contributing/samples/workflows/sequence` cho cú pháp `Workflow(edges=...)`); mã nguồn `langfuse-python` (`propagate_attributes`, `create_trace_id`, `create_score`).
- Công cụ AI đã dùng: Claude (Anthropic) để đọc repo và hướng dẫn theo từng checkpoint; gợi ý code TODO CP1–CP4 (tôi đã đọc, chạy test và có thể giải thích từng nhánh); giải thích lỗi encoding PowerShell và lỗi CI bỏ qua gate; kiểm tra repo sau mỗi lần push. Tôi đã **viết lại prompt bằng luật của mình trước khi register**, digest cuối cùng là `e3738b12170920b6`. Toàn bộ số liệu, trace id và audit trong báo cáo lấy từ các lần chạy với MSSV của tôi.