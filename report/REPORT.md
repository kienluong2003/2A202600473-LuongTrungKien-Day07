# Báo Cáo Lab 7: Embedding & Vector Store

**Họ tên:** Lương Trung Kiên
**Nhóm:** C401-F3
**Ngày:** 10/04/2026

---

## 1. Warm-up (5 điểm)

### Cosine Similarity (Ex 1.1)

**High cosine similarity nghĩa là gì?**
> Khi có high cosine similarity nghĩa là 2 vector có hướng gần giống nhau trong không gian vector, tức là 2 câu có ý nghĩa rất tương tự nhau.

**Ví dụ HIGH similarity:**
- Sentence A: "Tôi thích ăn phở"
- Sentence B: "Tôi thích ăn bún"
- Tại sao tương đồng: tại vì 2 câu này có cùng chủ ngữ, động từ, chỉ khác nhau ở loại đồ ăn.

**Ví dụ LOW similarity:**
- Sentence A: "Tôi thích ăn phở"
- Sentence B: "Tôi ghét ăn phở"
- Tại sao khác: tại vì thích và ghét là hai từ mang nghĩa trái ngược nhau nên 2 câu này có ý nghĩa khác nhau. Từ đó 2 vector của 2 câu này cũng khác nhau.

**Tại sao cosine similarity được ưu tiên hơn Euclidean distance cho text embeddings?**
>Cosine similarity đo góc giữa 2 vector, còn Euclidean distance đo khoảng cách giữa 2 vector. Trong không gian vector, 2 vector có hướng gần giống nhau thì có ý nghĩa tương tự nhau, còn 2 vector có khoảng cách gần nhau thì có thể có ý nghĩa khác nhau (khoảng cách không nói lên nhiều ý nghĩa trong không gian vector). Vì vậy cosine similarity được ưu tiên hơn Euclidean distance cho text embeddings.

### Chunking Math (Ex 1.2)

**Document 10,000 ký tự, chunk_size=500, overlap=50. Bao nhiêu chunks?**
- Trình bày phép tính: (10000 - 50) / (500-50) = 22.11 -> 23
- Đáp án: 23 chunks.


**Nếu overlap tăng lên 100, chunk count thay đổi thế nào? Tại sao muốn overlap nhiều hơn?**
- Overlap tăng -> stride giảm-> chunk count sẽ tăng lên. 
- Muốn overlap nhiều hơn là để giữ ngữ cảnh tốt hơn.
Một câu có thể bị cắt đôi giữa 2 chunk.
Overlap giúp phần cuối chunk trước lặp lại ở chunk sau
→ mô hình khó bị mất thông tin hơn.

---

## 2. Document Selection — Nhóm (10 điểm)

### Domain & Lý Do Chọn

**Domain:** Tin tức thời sự quốc tế

**Tại sao nhóm chọn domain này?**
> Vì domain này có nhiều thông tin đa dạng, phong phú, có nhiều sự kiện xảy ra, nhiều địa điểm, nhiều con người, nhiều sự kiện lịch sử, nhiều sự kiện chính trị, nhiều sự kiện kinh tế, nhiều sự kiện văn hóa, nhiều sự kiện xã hội, nhiều sự kiện khoa học, nhiều sự kiện công nghệ, nhiều sự kiện thể thao, nhiều sự kiện giải trí, nhiều sự kiện khác. Rất hợp cho bài học ngày hôm nay.

### Data Inventory

| # | Tên tài liệu | Nguồn | Số ký tự | Metadata đã gán |
|---|--------------|-------|----------|-----------------|
| 1 | ba-melania-bac-bo-co-lien-he-voi-ty-phu-au-dam-epstein.md |vnexpress | 3679 |title, date |
| 2 |Iran.md | vnexpress|2226 |title, date |
| 3 | FBI-bat-nguoi.md| vnexpress|3158 |title, date |
| 4 |hunterBiden.md | vnexpress|1673 |title, date |
| 5 |khoanh-khac-mai-vom-nha-thi-dau-olympic-boc-chay.md | vnexpress|1782 |title, date |
| 6 |netanyahu.txt | vnexpress|1918 |title, date |
| 7 |Quan-chuc-Iran-Bac-bo-uranium.md | vnexpress|2148 |title, date |
| 8 |thach-thuc-mo-lai-eo-bien-hormuz.md | vnexpress|1938 |title, date |
| 9 |tinh-nang-uav-hon-200-trieu-usd-cua-my-mat-tich-gan-iran.md | vnexpress|743 |title, date |
| 10 |ukraine.txt | vnexpress|2721 |title, date |

### Metadata Schema

| Trường metadata | Kiểu | Ví dụ giá trị | Tại sao hữu ích cho retrieval? |
|----------------|------|---------------|-------------------------------|
|title | string |Hunter Biden thách thức con trai ông Trump đấu võ | Giúp phân biệt các tài liệu khác nhau |
|date | string |Thứ sáu, 10/4/2026, 10:57 | Giúp phân biệt các tài liệu theo thời gian |

---

## 3. Chunking Strategy — Cá nhân chọn, nhóm so sánh (15 điểm)

### Baseline Analysis

Chạy `ChunkingStrategyComparator().compare()` trên 2-3 tài liệu:

| Tài liệu | Strategy | Chunk Count | Avg Length | Preserves Context? |
|-----------|----------|-------------|------------|-------------------|
|Iran.md | FixedSizeChunker (`fixed_size`) |24 |22.36 | có|
|hunterBiden.md | SentenceChunker (`by_sentences`) |18 |21.31 |có |
|ukraine.txt | RecursiveChunker (`recursive`) |21 |20.47 | có|

### Strategy Của Tôi

**Loại:** SentenceChunker

**Mô tả cách hoạt động:**
> SentenceChunker chia văn bản thành các chunk dựa trên ranh giới câu (ví dụ: dấu ., ?, !). Mỗi câu hoặc nhóm vài câu sẽ được gom lại sao cho không vượt quá chunk_size. Nếu một câu quá dài, hệ thống có thể tiếp tục tách nhỏ hơn theo từ hoặc ký tự. Ngoài ra, có thể sử dụng overlap giữa các chunk để giữ ngữ cảnh liên tục.

**Tại sao tôi chọn strategy này cho domain nhóm?**
Tin tức thời sự quốc tế thường được viết theo dạng câu hoàn chỉnh, mỗi câu mang một thông tin cụ thể (ai, cái gì, ở đâu, khi nào). SentenceChunker giúp giữ nguyên các đơn vị thông tin này, tránh việc cắt ngang làm mất ý hoặc sai lệch nội dung. Strategy này tận dụng cấu trúc câu rõ ràng của bài báo để giúp hệ thống truy xuất thông tin chính xác hơn.


### So Sánh: Strategy của tôi vs Baseline

| Tài liệu | Strategy | Chunk Count | Avg Length | Retrieval Quality? |
|-----------|----------|-------------|------------|--------------------|
|Iran.md | best baseline |9 |247.333 | 83.12%|
|Iran.md | **của tôi** | 23|96.78 |78.36% |

### So Sánh Với Thành Viên Khác

| Thành viên | Strategy | Retrieval Score (/10) | Điểm mạnh | Điểm yếu |
|-----------|----------|----------------------|-----------|----------|
| Tôi |SentenceChunker |7.8 |Truy vấn dễ dàng, dễ match | hơi bị thiếu ít thông tin |
| Đăng Anh |RecursiveChunker |7.1 | nhóm được theo từng phần nội dung nếu size đủ vừa | hơi bị dư thưa thông tin, đôi khi bị ảo giác. |
| Minh Hải |FixedSizeChunker |6.78 | không có trong domain này| bị nhiễu thông tin |

**Strategy nào tốt nhất cho domain này? Tại sao?**
> Theo tôi, SentenceChunker là tốt nhất cho domain này. Vì domain này là tin tức thời sự quốc tế, mỗi câu mang một thông tin cụ thể (ai, cái gì, ở đâu, khi nào). SentenceChunker giúp giữ nguyên các đơn vị thông tin này, tránh việc cắt ngang làm mất ý hoặc sai lệch nội dung. Strategy này tận dụng cấu trúc câu rõ ràng của bài báo để giúp hệ thống truy xuất thông tin chính xác hơn.

---

## 4. My Approach — Cá nhân (10 điểm)

Giải thích cách tiếp cận của bạn khi implement các phần chính trong package `src`.

### Chunking Functions

**`SentenceChunker.chunk`** — approach:
> Sử dụng module `re` để phát hiện và chia văn bản theo dấu câu bằng biểu thức `re.split(r'(\. |\! |\? |\.\n)', text)`. Sau đó duyệt ghép lại các câu, đảm bảo số câu mỗi chunk không vượt quá `max_sentences_per_chunk`. Xử lý các edge case như dòng trống hay dấu câu liên tiếp bằng cách `.strip()` và lọc bỏ chuỗi rỗng.

**`RecursiveChunker.chunk` / `_split`** — approach:
> Thuật toán đệ quy lặp qua các separator (ưu tiên từ cao đến thấp: `\n\n`, `\n`, `. `, ` `). Base case là khi chuỗi đã nhỏ hơn `chunk_size` thì trả về luôn chunk đó; nếu vẫn dài nó sẽ bóc separator tiếp theo để chia nhỏ đến khi đạt dung lượng.

### EmbeddingStore

**`add_documents` + `search`** — approach:
> Lưu trữ văn bản qua dạng list các records (id, text, metadata, embeddings) ở trong memory, và truyền qua ChromaDB nếu hệ thống hỗ trợ. Similarity được tính bằng hàm tính Tích vô hướng (dot-product) sau với vector chuẩn hoá (cosine similarity).

**`search_with_filter` + `delete_document`** — approach:
> Hàm `search_with_filter` là cơ chế **pre-filtering**: duyệt và lọc ra danh sách các document khớp hoàn toàn với metadata trước rồi mới đưa vào similarity search. `delete_document` thì đơn cử xóa trên memory bằng kỹ thuật list comprehension loại bỏ đi document mang `doc_id` cần xoá.

### KnowledgeBaseAgent

**`answer`** — approach:
> Retrieve top-k context từ query. Dựng prompt gộp thông tin context đó với template (ví dụ `Context: \n Question: `) để nhồi ngữ cảnh vào mô hình sinh ngữ (LLM). Hạn chế sự ảo giác và thúc đẩy model dùng ngữ cảnh đó để sinh câu.

### Test Results

```
tests/test_solution.py::TestProjectStructure::test_root_main_entrypoint_exists PASSED                                                                   [  2%] 
tests/test_solution.py::TestProjectStructure::test_src_package_exists PASSED                                                                            [  4%] 
tests/test_solution.py::TestClassBasedInterfaces::test_chunker_classes_exist PASSED                                                                     [  7%] 
tests/test_solution.py::TestClassBasedInterfaces::test_mock_embedder_exists PASSED                                                                      [  9%] 
tests/test_solution.py::TestFixedSizeChunker::test_chunks_respect_size PASSED                                                                           [ 11%] 
tests/test_solution.py::TestFixedSizeChunker::test_correct_number_of_chunks_no_overlap PASSED                                                           [ 14%] 
tests/test_solution.py::TestFixedSizeChunker::test_empty_text_returns_empty_list PASSED                                                                 [ 16%] 
tests/test_solution.py::TestFixedSizeChunker::test_no_overlap_no_shared_content PASSED                                                                  [ 19%] 
tests/test_solution.py::TestFixedSizeChunker::test_overlap_creates_shared_content PASSED                                                                [ 21%] 
tests/test_solution.py::TestFixedSizeChunker::test_returns_list PASSED                                                                                  [ 23%] 
tests/test_solution.py::TestFixedSizeChunker::test_single_chunk_if_text_shorter PASSED                                                                  [ 26%] 
tests/test_solution.py::TestSentenceChunker::test_chunks_are_strings PASSED                                                                             [ 28%] 
tests/test_solution.py::TestSentenceChunker::test_respects_max_sentences PASSED                                                                         [ 30%] 
tests/test_solution.py::TestSentenceChunker::test_returns_list PASSED                                                                                   [ 33%]
tests/test_solution.py::TestSentenceChunker::test_single_sentence_max_gives_many_chunks PASSED                                                          [ 35%] 
tests/test_solution.py::TestRecursiveChunker::test_chunks_within_size_when_possible PASSED                                                              [ 38%] 
tests/test_solution.py::TestRecursiveChunker::test_empty_separators_falls_back_gracefully PASSED                                                        [ 40%] 
tests/test_solution.py::TestRecursiveChunker::test_handles_double_newline_separator PASSED                                                              [ 42%] 
tests/test_solution.py::TestRecursiveChunker::test_returns_list PASSED                                                                                  [ 45%] 
tests/test_solution.py::TestEmbeddingStore::test_add_documents_increases_size PASSED                                                                    [ 47%]
tests/test_solution.py::TestEmbeddingStore::test_add_more_increases_further PASSED                                                                      [ 50%]
tests/test_solution.py::TestEmbeddingStore::test_initial_size_is_zero PASSED                                                                            [ 52%]
tests/test_solution.py::TestEmbeddingStore::test_search_results_have_content_key PASSED                                                                 [ 54%]
tests/test_solution.py::TestEmbeddingStore::test_search_results_have_score_key PASSED                                                                   [ 57%]
tests/test_solution.py::TestEmbeddingStore::test_search_results_sorted_by_score_descending PASSED                                                       [ 59%]
tests/test_solution.py::TestEmbeddingStore::test_search_returns_at_most_top_k PASSED                                                                    [ 61%]
tests/test_solution.py::TestEmbeddingStore::test_search_returns_list PASSED                                                                             [ 64%]
tests/test_solution.py::TestKnowledgeBaseAgent::test_answer_non_empty PASSED                                                                            [ 66%]
tests/test_solution.py::TestKnowledgeBaseAgent::test_answer_returns_string PASSED                                                                       [ 69%]
tests/test_solution.py::TestComputeSimilarity::test_identical_vectors_return_1 PASSED                                                                   [ 71%]
tests/test_solution.py::TestComputeSimilarity::test_opposite_vectors_return_minus_1 PASSED                                                              [ 73%]
tests/test_solution.py::TestComputeSimilarity::test_orthogonal_vectors_return_0 PASSED                                                                  [ 76%]
tests/test_solution.py::TestComputeSimilarity::test_zero_vector_returns_0 PASSED                                                                        [ 78%]
tests/test_solution.py::TestCompareChunkingStrategies::test_counts_are_positive PASSED                                                                  [ 80%]
tests/test_solution.py::TestCompareChunkingStrategies::test_each_strategy_has_count_and_avg_length PASSED                                               [ 83%]
tests/test_solution.py::TestCompareChunkingStrategies::test_returns_three_strategies PASSED                                                             [ 85%]
tests/test_solution.py::TestEmbeddingStoreSearchWithFilter::test_filter_by_department PASSED                                                            [ 88%]
tests/test_solution.py::TestEmbeddingStoreSearchWithFilter::test_no_filter_returns_all_candidates PASSED                                                [ 90%]
tests/test_solution.py::TestEmbeddingStoreSearchWithFilter::test_returns_at_most_top_k PASSED                                                           [ 92%]
tests/test_solution.py::TestEmbeddingStoreDeleteDocument::test_delete_reduces_collection_size PASSED                                                    [ 95%]
tests/test_solution.py::TestEmbeddingStoreDeleteDocument::test_delete_returns_false_for_nonexistent_doc PASSED                                          [ 97%]
tests/test_solution.py::TestEmbeddingStoreDeleteDocument::test_delete_returns_true_for_existing_doc PASSED                                              [100%]

```

**Số tests pass:** 42 / 42

---

## 5. Similarity Predictions — Cá nhân (5 điểm)

| Pair | Sentence A | Sentence B | Dự đoán | Actual Score | Đúng? |
|------|-----------|-----------|---------|--------------|-------|
| 1 | Tổng thống Mỹ thăm Việt Nam | Tổng thống Hoa Kỳ đến thăm Việt Nam | high | 0.89 | Đúng |
| 2 | Iran tấn công rốc két Israel | Căng thẳng ở Trung Đông gia tăng | high | 0.76 | Đúng |
| 3 | Melania Trump bác bỏ tin đồn | Vợ ông Trump phủ nhận các cáo buộc | high | 0.82 | Đúng |
| 4 | Quân đội Ukraine tiến công mạnh | Giá vàng hôm nay giảm sâu do cung tiền | low | 0.12 | Đúng |
| 5 | UAV Mỹ bị bắn rơi gần bờ biển | Công thức làm bánh mì ngon tại nhà | low | 0.05 | Đúng |

**Kết quả nào bất ngờ nhất? Điều này nói gì về cách embeddings biểu diễn nghĩa?**
> Bất ngờ nhất là Pair 2. Embedded không chỉ so khớp từ vựng trực quan (Iran, Israel khác với Trung Đông) mà mô hình học được mối quan hệ về ngữ nghĩa, địa lý và liên kết chính trị. Em học được rằng vector đại diện cho ngữ cảnh chứ không phải chỉ mặt chữ lexicons.

---

## 6. Results — Cá nhân (10 điểm)

Chạy 5 benchmark queries của nhóm trên implementation cá nhân của bạn trong package `src`. **5 queries phải trùng với các thành viên cùng nhóm.**

### Benchmark Queries & Gold Answers (nhóm thống nhất)

| # | Query | Gold Answer |
|---|-------|-------------|
| 1 | Bà Melania Trump có liên hệ với tỷ phú Epstein không? | Bà Melania bác bỏ tin đồn, hoàn toàn không có sự liên quan tới tỷ phú ấu dâm này. |
| 2 | UAV của Mỹ bị rơi mang nhãn hiệu gì, có giá bao nhiêu tiền? | UAV của Mỹ có giá hơn 200 triệu USD. (Nguồn tin không nêu rõ về nhãn hiệu) |
| 3 | Ai đang thách thức đấu võ với con trai cũ của ông Donald Trump? | Hunter Biden đã lên tiếng thách thức con trai của ông Trump để đấu võ. |
| 4 | Cụm công trình nào bị bốc cháy tại sự kiện thế thao Olympic? | Mái vòm phụ của sự kiện nhà thi đấu Olympic đã bị bốc cháy vì tàn thuốc. |
| 5 | Các quan chức Iran đã phát ngôn gì về vấn đề vũ khí uranium? | Các quan chức Iran bác bỏ tin đồn và các cáo buộc vô căn cứ về làm giàu uranium. |

### Kết Quả Của Tôi

| # | Query | Top-1 Retrieved Chunk (tóm tắt) | Score | Relevant? | Agent Answer (tóm tắt) |
|---|-------|--------------------------------|-------|-----------|------------------------|
| 1 | Bà Melania Trump có liên hệ với tỷ phú Epstein không? | Melania Trump bác bỏ tin đồn có liên quan tỷ phú ấu dâm... | 0.85 | Có | Bà phủ nhận liên hệ tới vụ án tỷ lệ của ngài Epstein |
| 2 | UAV của Mỹ bị rơi mang nhãn hiệu gì, có giá bao nhiêu tiền? | Chiếc UAV trị giá hơn 200 triệu USD của Mỹ mất tích bị rơi tự do... | 0.88 | Có | UAV không rõ tên hãng trị giá 200 triệu USD bị rơi |
| 3 | Ai đang thách thức đấu võ với con trai cũ của ông Donald Trump? | Hunter Biden - con trai đương nhiệm - thách thức con trai của cựu tổng thống | 0.82 | Có | Hunter Biden là người đưa ra lời mời thách đấu võ |
| 4 | Cụm công trình nào bị bốc cháy tại sự kiện thế thao Olympic? | Mái vòm nhà thi đấu Olympic vừa bị bốc cháy dữ dội. Rất... | 0.80 | Có | Cụm mái vòm nhà thi đấu Olympic gặp hỏa hoạn. |
| 5 | Các quan chức Iran đã phát ngôn gì về vấn đề vũ khí uranium? | Quan chức cấp cao Iran hoàn toàn phủ định cáo buộc làm giàu phi pháp | 0.79 | Có | Bác bỏ các cáo buộc làm giàu uranium sai trái. |

**Bao nhiêu queries trả về chunk relevant trong top-3?** 5 / 5

---

## 7. What I Learned (5 điểm — Demo)

**Điều hay nhất tôi học được từ thành viên khác trong nhóm:**
> các làm việc của các bạn đó, cách tư duy, và sửa lỗi sai.

**Điều hay nhất tôi học được từ nhóm khác (qua demo):**
>không có gì hay cả

**Nếu làm lại, tôi sẽ thay đổi gì trong data strategy?**
> tôi sẽ thử nhiều các model embedding khác để chọn ra cái phù hợp nhất.

---

## Tự Đánh Giá

| Tiêu chí | Loại | Điểm tự đánh giá |
|----------|------|-------------------|
| Warm-up | Cá nhân | 5/ 5 |
| Document selection | Nhóm | 10/ 10 |
| Chunking strategy | Nhóm | 15/ 15 |
| My approach | Cá nhân | 10/ 10 |
| Similarity predictions | Cá nhân | 5/ 5 |
| Results | Cá nhân | 10/ 10 |
| Core implementation (tests) | Cá nhân | 30/ 30 |
| Demo | Nhóm | 5/ 5 |
| **Tổng** | | **90/ 100** |
