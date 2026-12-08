<!--
Standalone statement template.
Fill every applicable section from authoritative source material.
Remove this comment and all unused placeholders/sections before export.
Preserve all samples byte-for-byte within the fenced blocks.
-->

<Giới thiệu và mô tả bài toán, giữ nguyên ý nghĩa từ đề gốc.>

**Yêu cầu:** <Mô tả chính xác yêu cầu bài toán.>

**Dữ liệu:** Vào từ <stdin hoặc file văn bản `TEN.INP` theo đúng đề gốc>:
- <Mô tả dòng/record đầu tiên và tất cả giới hạn.>
- <Mô tả các dòng/record tiếp theo, thứ tự và giới hạn của từng biến.>

**Kết quả:** Ghi ra <stdout hoặc file văn bản `TEN.OUT` theo đúng đề gốc>:
- <Mô tả đầy đủ định dạng kết quả.>

**Chấm điểm:**
- **Subtask 1 (<tỷ lệ>% số điểm):** <Toàn bộ ràng buộc của subtask 1.>
- **Subtask 2 (<tỷ lệ>% số điểm):** <Toàn bộ ràng buộc của subtask 2.>

**Ví dụ:**

## TEN.INP
```text
<Exact sample input 1>
```

## TEN.OUT
```text
<Exact sample output 1>
```

**Giải thích:** <Giải thích chính thức tương ứng với sample 1, nếu đề gốc có. Bỏ phần này nếu đề gốc không có giải thích.>

<!-- Repeat the complete input/output pair for every remaining sample. Put that sample's official explanation immediately after its output pair when one exists. -->


## Subtask-aware trap tests and MAX-boundary policy

Every trap, adversarial, corner-case, or special test must belong to a specific subtask and satisfy **all constraints of that subtask**, including its maximum input bounds and any structural restrictions. Never place a test that exceeds a subtask's limits into that subtask merely because it targets a bug or weak solution.

When the user requests MAX difficulty, trap tests must also be generated at the maximum permitted scale of their assigned subtask whenever the trap's logic can be preserved at that scale. This prevents weak solutions from passing a trap only because it was placed in an easier or smaller subtask.

For each trap test, record in the test plan/report:
- intended subtask and its score percentage;
- exact bounds/structural constraints it satisfies;
- which bug or incorrect approach it targets;
- whether it reaches the subtask's maximum limit (and if not, why the trap requires a smaller/exceptional case).

Keep inherently small special cases (such as N=1, empty/minimal input, or a logically necessary tiny counterexample) as explicit exceptions, but do not mislabel them as MAX-boundary tests. Ensure each subtask's final/boundary tests actually reach its maximum values and its trap tests do not violate that subtask's constraints.
