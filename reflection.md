# Individual reflection

## 1. Role cụ thể trong nhóm
User Stories 4 paths, Tối ưu prompt, tóm tắt hội thoại cho downstream task (RL, analysis)    

## 2. Đóng góp cụ thể
- Implement `src/react_agent/summarizer.py` để sau khi agent trả lời xong thì tự sinh summary của hội thoại, gồm phần tóm tắt, xe được nhắc đến, nhu cầu khách hàng, đánh giá tư vấn, và raw conversation.
- Xây pipeline embedding bằng `sentence-transformers/all-MiniLM-L6-v2` và lưu vào FAISS local, có chunking theo paragraph + overlap để giữ ngữ nghĩa khi text dài.
- Viết script `scripts/push_context_summaries_to_faiss.py` để backfill toàn bộ summary cũ từ `data_vf/data/context/` vào FAISS, có chống trùng bằng ID deterministic để không add lại chunk đã có.
- Cải thiện prompt cho usecase khách hàng không đủ ngân sách đề xuất khách hàng tăng ngân sách, usecase không có xe đúng với tiêu chí của khách hàng nhưng vẫn gợi ý 

## 3. SPEC mạnh/yếu
- **Mạnh nhất:** User Stories 4 Paths cụ thể, có hướng giải quyết cho từng Path
- **Yếu nhất:** spec ghi "Sync thủ công mỗi tuần hoặc khi có campaign mới.". Rủi ro lớn nhưng trình bày thiếu chi tiết.

## 4. Đóng góp khác
- Debug và chỉnh lại cơ chế chống trùng để tránh push lại cùng một chunk vào vector store khi chạy nhiều lần.
- Thêm lệnh chạy trong `Makefile` để tiện thao tác local, giảm việc phải nhớ command dài.
- Test lại prompt/summarizer workflow để đảm bảo summary sinh ra đúng format Markdown và không làm hỏng luồng trả lời chính của agent.

## 5. Điều học được
- Chunking và metadata rất quan trọng. Nghĩ chỉ cần đổi model embedding là đủ, nhưng thực tế nếu chunk cắt sai chỗ hoặc không gắn `source`, `thread_id`, `chunk_index` rõ ràng thì retrieval rất khó ghép lại đúng ngữ cảnh và khó dùng cho các bài toán sau này như RL hay analysis.
- Demo hackathon thì ưu tiên dùng embedding model nhanh và chấp nhận sai sót thay vì chậm và chính xác
- Sử dụng langsmith
- Gen 3D, three.js

## 6. Nếu làm lại
- Cải thiện khả năng làm việc nhóm của bản thân
- Làm thêm phần đặt lịch, trải nghiệm vision online (view thiết kế, trải nghiệm bên trong xe)

## 7. AI giúp gì / AI sai gì
- **Giúp:** brainstorm cấu trúc pipeline, gợi ý chunking theo paragraph, đề xuất deterministic ID để chống trùng, và phác nhanh script ingest/backfill. Rút ngắn thời gian chuyển ý tưởng sang code mẫu.
- **Sai/mislead:** AI sai hoặc mislead ở chỗ nó có xu hướng đề xuất giải pháp quá "đầy đủ" so với scope của hackathon, ví dụ đẩy sang Qdrant/Docker, thêm nhiều lớp abstraction hoặc thay đổi kiến trúc khi một giải pháp FAISS local đã đủ dùng. Nếu không tự kiểm soát scope thì rất dễ bị kéo sang làm nhiều thứ không cần thiết. 
- **Bài học:**  là phải dùng AI như công cụ tăng tốc, nhưng quyết định cuối cùng vẫn phải bám theo mục tiêu và thời gian của team.