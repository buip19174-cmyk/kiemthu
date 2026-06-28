# Đặc Tả Chi Tiết Dự Án Speak Joy

## 1. Mục đích tài liệu

Tài liệu này mô tả toàn bộ dự án `Speak Joy` ở trạng thái hiện tại của codebase, bao gồm:

- mục tiêu sản phẩm
- vai trò người dùng
- tính năng chính
- kiến trúc frontend, backend, AI service
- mô hình dữ liệu
- luồng nghiệp vụ chính
- cấu hình môi trường và triển khai
- các điểm cần lưu ý khi mở rộng hệ thống

Tài liệu này ưu tiên phản ánh **đúng code hiện tại** hơn là ý tưởng thiết kế ban đầu.

## 2. Tổng quan sản phẩm

`Speak Joy` là một nền tảng web hỗ trợ trẻ em luyện tiếng Anh, với hai hướng học chính:

- `SpeakJoy`: trò chuyện tự do với AI theo kiểu cuộc gọi/voice chat
- `Kid Bot`: luyện theo chủ đề, theo bộ từ, theo câu hỏi gợi ý

Đối tượng sử dụng trực tiếp:

- trẻ em: tương tác với AI, luyện nói, làm bài theo chủ đề
- phụ huynh: đăng nhập, tạo hồ sơ bé, chọn bé đang học, cấu hình AI key/model, xem tiến độ

Giá trị cốt lõi của sản phẩm:

- tạo trải nghiệm học nói tiếng Anh thân thiện với trẻ
- cho phép phụ huynh kiểm soát cấu hình AI
- kết hợp ASR, LLM, TTS để tạo vòng lặp nghe - nói - phản hồi
- lưu lại tiến độ học theo bé, chủ đề, bài học và streak

## 3. Phạm vi hệ thống

Hệ thống hiện tại gồm 2 repo chính:

- frontend: `E:\test\speak joy\fe`
- backend: `E:\test\speak joy\be`

Thư mục gốc `E:\test\speak joy` dùng để:

- điều phối chạy local
- chứa Docker Compose
- chứa tài liệu, script, bản clean worktree và ghi chú triển khai

## 4. Vai trò người dùng

### 4.1. Phụ huynh

Có thể:

- đăng ký, đăng nhập
- đăng nhập qua Google/Facebook OAuth
- tạo, sửa, xóa hồ sơ bé
- chọn bé đang học
- cấu hình API key, provider, base URL, model
- xem topics, lịch sử, streak và thông tin học tập

### 4.2. Trẻ em

Có thể:

- chọn chế độ học
- nói chuyện trực tiếp với AI ở luồng `SpeakJoy`
- chọn chủ đề, bộ từ, câu hỏi trong `Kid Bot`
- nhận phản hồi bằng âm thanh và chữ

### 4.3. Quản trị viên

Code backend có trường `role` trong `users`, hỗ trợ `parent` và `admin`.

Hiện tại sản phẩm chủ yếu xoay quanh `parent`. `admin` là hook dữ liệu/ủy quyền cho mở rộng sau.

## 5. Kiến trúc tổng thể

```mermaid
flowchart LR
    U["Parent / Child"] --> FE["Next.js Frontend"]
    FE --> API["FastAPI Backend"]
    API --> DB["Postgres / Supabase"]
    API --> AI["AI Service mounted at /api/ai"]
    AI --> ASR["ASR Provider"]
    AI --> LLM["LLM Provider"]
    AI --> TTS["TTS Provider"]
    AI --> DATA["Vocabulary dataset / DB"]
```

### 5.1. Frontend

- framework: `Next.js 16` App Router
- UI: React 19 + Tailwind + Radix
- animation: Rive + Lottie
- theme: `next-themes`
- i18n: `i18next`, `react-i18next`

### 5.2. Backend

- framework: `FastAPI`
- database driver: `psycopg2`
- auth: JWT + cookie session
- business logic tách theo `routes -> services -> repositories`

### 5.3. AI service

AI service đang được mount trực tiếp vào backend chính qua:

- `be.app.main` mount `be.ai_service.app` vào `/api/ai`

Điều này có nghĩa local/prod hiện tại chỉ cần **một backend app** phục vụ cả:

- API nghiệp vụ
- AI endpoints
- WebSocket SpeakJoy

## 6. Công nghệ sử dụng

### 6.1. Frontend

Các dependency chính trong `fe/package.json`:

- `next`
- `react`, `react-dom`
- `tailwindcss`
- `radix-ui`
- `react-hook-form`
- `framer-motion`
- `zustand`
- `next-themes`
- `@rive-app/react-canvas`
- `@lottiefiles/dotlottie-react`
- `lottie-react`

### 6.2. Backend

Các dependency chính trong `be/requirements.fastapi.txt`:

- `fastapi`
- `uvicorn`
- `python-dotenv`
- `pydantic`
- `psycopg2-binary`
- `PyJWT`
- `bcrypt`
- `httpx`
- `numpy`
- `soundfile`
- `python-multipart`
- `av`
- `dashscope`
- `supabase`

## 7. Cấu trúc frontend

### 7.1. Các route chính

Trong `fe/app` hiện có các màn chính:

- `/(auth)/login`
- `/(auth)/register`
- `/(dashboard)/home`
- `/(dashboard)/parent-settings`
- `/(dashboard)/topics`
- `/(dashboard)/topics/[topicId]`
- `/(dashboard)/kid-bot`
- `/(dashboard)/kit-bot`
- `/(dashboard)/SpeakJoy`
- `/(dashboard)/practice/[sessionId]`
- `/(dashboard)/session/history`

### 7.2. Nhóm tính năng frontend

#### Auth

- file chính:
  - `E:\test\speak joy\fe\app\(auth)\login\page.tsx`
  - `E:\test\speak joy\fe\app\(auth)\register\page.tsx`
  - `E:\test\speak joy\fe\features\auth\components\AuthDrawer.tsx`

Chức năng:

- đăng nhập/đăng ký phụ huynh
- giao diện dark/light
- mở drawer login từ landing/entrypoint

#### Dashboard / Home

- file chính:
  - `E:\test\speak joy\fe\app\(dashboard)\home\page.tsx`

Chức năng:

- màn chọn chế độ học
- hiển thị 2 thẻ chính:
  - trò chuyện tự do
  - trò chuyện theo chủ đề
- hiển thị streak
- điều hướng vào `SpeakJoy` và `Kid Bot`

#### Parent settings

- file chính:
  - `E:\test\speak joy\fe\app\(dashboard)\parent-settings\page.tsx`
  - `E:\test\speak joy\fe\features\parent-settings\components\AiConfigPanel.tsx`
  - `E:\test\speak joy\fe\features\parent-settings\components\ChildManager.tsx`

Chức năng:

- xem thông tin phụ huynh
- cấu hình AI key/model/base URL
- quản lý danh sách bé
- thêm/sửa/xóa bé bằng modal

#### Topics

- file chính:
  - `E:\test\speak joy\fe\app\(dashboard)\topics\page.tsx`
  - `E:\test\speak joy\fe\app\(dashboard)\topics\[topicId]\page.tsx`
  - `E:\test\speak joy\fe\lib\backend-topics.ts`

Chức năng:

- liệt kê chủ đề học
- hiển thị chi tiết một chủ đề
- nhóm từ vựng thành `word sets`
- chuẩn bị bước vào luồng luyện nói theo bộ từ

#### Kid Bot

- file chính:
  - `E:\test\speak joy\fe\app\(dashboard)\kid-bot\page.tsx`
  - `E:\test\speak joy\fe\features\kid-bot\components\KidBotPractice.tsx`

Chức năng:

- luyện nói theo chủ đề
- lấy topic từ backend
- dùng vocabulary/questions/assets để tạo lesson flow
- có fallback render an toàn nếu snapshot/topic fail

#### SpeakJoy

- file chính:
  - `E:\test\speak joy\fe\app\(dashboard)\SpeakJoy\page.tsx`
  - `E:\test\speak joy\fe\hooks\useSpeakJoyCall.ts`
  - `E:\test\speak joy\fe\lib\speakjoy-realtime.ts`

Chức năng:

- gọi WebSocket tới AI service
- ghi âm từ microphone
- hiển thị partial transcript
- hiển thị chat bubble của bé và Joy
- phát TTS phản hồi theo chunk
- lưu full-call recording phục vụ history

### 7.3. API proxy ở frontend

Frontend dùng nhiều route handler nội bộ để gọi backend:

- `/api/auth/*`
- `/api/topics/*`
- `/api/ai/practice/*`

Lợi ích:

- không để browser gọi thẳng tất cả backend endpoint
- dễ gắn token/cookie ở server side
- làm lớp normalize response

## 8. Cấu trúc backend

### 8.1. Entry point

Backend chính:

- `E:\test\speak joy\be\app\main.py`

Vai trò:

- cấu hình `FastAPI`
- bật `CORS`
- mount route auth, children, health, sessions, topics, recordings
- mount AI service vào `/api/ai`

### 8.2. Route modules

Các route hiện tại:

- `auth.py`
- `children.py`
- `health.py`
- `recordings.py`
- `sessions.py`
- `topics.py`

### 8.3. Service layer

Các service chính:

- `auth_service.py`
- `children_service.py`
- `oauth_service.py`
- `sessions_service.py`
- `topics_service.py`

### 8.4. Repository layer

Repository là nơi truy vấn DB trực tiếp qua `psycopg2`.

Vai trò:

- ẩn SQL khỏi route
- gom logic truy vấn theo domain
- hỗ trợ service layer tái sử dụng

## 9. AI service

### 9.1. Entry point

- `E:\test\speak joy\be\ai_service\app.py`

Đây là file quan trọng nhất của phần AI hiện tại.

### 9.2. Chức năng chính của AI service

- nhận audio luyện nói qua HTTP
- nhận voice conversation qua WebSocket
- gọi ASR để lấy transcript
- chấm điểm phát âm
- gọi LLM để sinh phản hồi
- gọi TTS để sinh audio phản hồi
- phục vụ `Kid Bot`
- phục vụ `SpeakJoy`
- tải vocabulary từ Supabase/Postgres hoặc JSON dataset

### 9.3. AI providers đang hỗ trợ

Theo config hiện tại, hệ thống có thể dùng:

- ASR:
  - ComfyUI/Qwen ASR
  - DashScope/Qwen API
- TTS:
  - ComfyUI/Qwen TTS
  - DashScope realtime TTS
- LLM:
  - Gemini
  - OpenAI-compatible
  - Claude
  - Qwen

### 9.4. Dữ liệu từ vựng

AI service có thể load vocabulary từ:

- Supabase/Postgres
- JSON dataset:
  - `E:\test\speak joy\be\get_data\kids_english_dataset_10000_retopic.json`

### 9.5. Practice HTTP flow

Route quan trọng:

- `POST /api/ai/practice/audio`
- `POST /api/ai/practice/audio/stream`

Frontend gửi:

- audio blob/wav
- target text
- topic
- current word
- child age
- provider
- speaker

AI service trả:

- transcript
- score
- is_correct
- feedback_en
- correction
- hint
- tts_response
- audio_base64
- sample_rate

### 9.6. SpeakJoy WebSocket flow

Route:

- `WS /api/ai/ws/speakjoy`

Trạng thái luồng:

- mic mở ở frontend
- frontend gửi audio chunks / control messages
- backend xử lý partial/final ASR
- LLM sinh phản hồi
- TTS chia chunk và phát dần

Phần này đã được tối ưu thêm nhiều lần trong codebase:

- queue outbound trước khi WS ready
- hiển thị text trong bubble chat
- giảm TTS prebuffer
- nới threshold mic
- hỗ trợ event-driven flow cho ASR session

## 10. Mô hình dữ liệu

Schema hiện tại nằm ở:

- `E:\test\speak joy\be\app\db\schema.sql`

### 10.1. Bảng `users`

Lưu phụ huynh / admin:

- email
- username
- password_hash
- display_name
- role
- is_active
- last_login_at

### 10.2. Bảng `user_ai_configs`

Lưu cấu hình AI của phụ huynh:

- provider
- base_url
- model_name
- api_key_encrypted
- api_key_last4
- extra_settings

### 10.3. Bảng `children`

Lưu hồ sơ bé:

- parent_user_id
- name
- birth_year
- english_level
- native_language
- notes
- streak
- last_practice_date
- total_pronunciations
- total_completed_lessons

### 10.4. Bảng `topics`

Lưu chủ đề học:

- name
- slug

### 10.5. Bảng `vocabulary_items`

Lưu từ vựng của topic:

- topic_id
- source_id
- word
- ipa
- vietnamese
- age_group
- example
- raw_payload

### 10.6. Bảng `vocabulary_questions`

Mỗi từ có nhiều câu hỏi:

- vocabulary_item_id
- question_order
- question_en
- question_vi

### 10.7. Bảng `vocabulary_assets`

Asset của từ vựng:

- image URL
- asset type
- order

### 10.8. Bảng `learning_sessions`

Phiên học:

- user_id
- child_id
- topic_id
- status
- started_at
- ended_at
- turn_count
- overall_score
- summary

### 10.9. Bảng `lesson_progress`

Tiến độ bài theo bé:

- child_id
- topic_id
- lesson_key
- lesson_title
- status
- pronunciation_attempts
- score
- completed_at
- last_practiced_at
- metadata

### 10.10. Bảng `child_daily_activity`

Theo dõi hoạt động hàng ngày:

- child_id
- activity_date
- sessions_count
- pronunciations_count
- lessons_completed_count

## 11. Luồng nghiệp vụ chính

### 11.1. Đăng ký / đăng nhập

1. phụ huynh mở `/login` hoặc `/register`
2. frontend gọi `/api/auth/register` hoặc `/api/auth/login`
3. backend tạo user / xác thực password
4. backend trả JWT + set cookie `speakjoy-session`
5. frontend vào khu dashboard

Hệ thống cũng hỗ trợ:

- `GET /api/auth/google/start`
- `GET /api/auth/facebook/start`

### 11.2. Tạo bé đầu tiên

1. phụ huynh vào `parent-settings`
2. nhấn `Add child`
3. modal mở giữa màn hình
4. nhập tên, tuổi, mục tiêu học
5. frontend gọi `POST /api/children`
6. backend tạo bản ghi `children`
7. frontend cập nhật snapshot và active child

### 11.3. Cấu hình AI

1. phụ huynh nhập API key / base URL / model
2. frontend gửi request cập nhật child/profile config
3. backend `upsert_ai_config`
4. `api_key` được mã hóa hoặc lưu theo cơ chế hiện hành
5. runtime AI config sẽ được dùng ở practice flow

### 11.4. Chọn chủ đề học

1. frontend gọi `GET /api/topics`
2. backend `list_topics_service`
3. backend đếm progress theo child nếu có `childId`
4. frontend hiển thị thẻ chủ đề
5. khi chọn một topic:
   - gọi `GET /api/topics/{topicId}`
   - lấy vocabulary items, questions, assets
   - nhóm thành `word sets`

### 11.5. Hoàn thành bài topic

1. frontend gửi:
   - `childId`
   - `lessonKey`
   - `mouthCount`
   - `score`
2. backend gọi `complete_topic_lesson_service`
3. backend cập nhật:
   - lesson_progress
   - child_daily_activity
   - streak
   - completed lessons

### 11.6. Luồng SpeakJoy

1. vào `/SpeakJoy`
2. frontend mở WebSocket
3. frontend kiểm tra mic permission
4. gửi config mở phiên
5. AI service bắt đầu session
6. frontend ghi âm
7. backend xử lý ASR
8. partial/final transcript đẩy về UI
9. backend gọi LLM
10. backend tạo TTS theo chunk
11. frontend phát audio, hiển thị bubble chat
12. kết thúc call thì lưu full-call recording blob để phục vụ history

### 11.7. Luồng Kid Bot

1. chọn topic hoặc topicId
2. vào `/kid-bot`
3. page lấy topic + child snapshot
4. render `KidBotPractice`
5. bé luyện từng từ/bộ từ
6. audio được gửi sang AI practice endpoint
7. AI trả transcript + score + feedback + audio

## 12. API chính của backend

### 12.1. Auth

- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/logout`
- `GET /api/auth/me`
- `GET /api/auth/google/start`
- `GET /api/auth/google/callback`
- `GET /api/auth/facebook/start`
- `GET /api/auth/facebook/callback`

### 12.2. Children

- `GET /api/children`
- `POST /api/children`
- `GET /api/children/{child_id}`
- `PATCH /api/children/{child_id}`
- `DELETE /api/children/{child_id}`
- `GET /api/children/{child_id}/ai-config`
- `GET /api/children/{child_id}/missions`

### 12.3. Topics

- `GET /api/topics`
- `GET /api/topics/{topic_id}`
- `POST /api/topics/{topic_id}/complete`

### 12.4. Sessions

- `GET /api/sessions`
- `POST /api/sessions`
- `GET /api/sessions/{session_id}`
- `POST /api/sessions/{session_id}/end`

### 12.5. Recordings

- `GET /api/recordings/...`

Lưu ý:

- local có cơ chế fallback nếu `supabase` package hoặc cấu hình storage chưa sẵn
- production cần đủ `SUPABASE_URL`, `SUPABASE_SERVICE_KEY`, bucket recording

### 12.6. AI endpoints

- `POST /api/ai/practice/audio`
- `POST /api/ai/practice/audio/stream`
- `POST /api/ai/chat/stream`
- `WS /api/ai/ws/speakjoy`

## 13. Cấu hình và biến môi trường

### 13.1. Backend nghiệp vụ

Quan trọng:

- `DATABASE_URL`
- `DIRECT_URL`
- `JWT_SECRET`
- `CORS_ORIGINS`
- `MASTER_SECRET`
- `ENCRYPTION_KEY`
- `FRONTEND_BASE_URL`
- `AUTH_SUCCESS_REDIRECT_PATH`
- `GOOGLE_CLIENT_ID`
- `GOOGLE_CLIENT_SECRET`
- `GOOGLE_REDIRECT_URI`
- `FACEBOOK_*`

### 13.2. AI service

Quan trọng:

- `ASR_PROVIDER`
- `ASR_API_KEY`
- `ASR_API_MODEL`
- `ASR_API_BASE_URL`
- `COMFYUI_URL`
- `COMFYUI_ASR_WORKFLOW`
- `COMFYUI_TTS_WORKFLOW`
- `TTS_PROVIDER`
- `TTS_API_KEY`
- `TTS_API_MODEL`
- `TTS_API_URL`
- `AI_PROVIDER`
- `AI_API_KEY`
- `AI_MODEL`
- `GEMINI_BASE_URL`
- `VOCAB_SOURCE`
- `SCORE_MODE`

### 13.3. Seed dữ liệu chủ đề

Script:

- `E:\test\speak joy\be\app\db\seed_topics.py`

Vai trò:

- seed `topics`, `vocabulary_items`, `vocabulary_questions`, `vocabulary_assets`
- dùng dataset JSON
- bỏ qua nếu DB đã có dữ liệu
- có thể force bằng `TOPICS_SEED_FORCE=true`

## 14. Triển khai và vận hành

### 14.1. Chạy local

File:

- `E:\test\speak joy\start-all.bat`

Khởi động:

- backend ở `http://localhost:8000`
- frontend ở `http://localhost:3005`

AI hiện được mount trong backend chính, không cần chạy service AI riêng ở `8001` cho flow hiện tại.

### 14.2. Docker local

`docker-compose.yml` chạy các service:

- `be`
- `fe`
- `web` (nginx)
- `tunnel` (Cloudflare, profile riêng)

### 14.3. Production

Production phụ thuộc vào:

- backend image/deploy pipeline
- frontend image/deploy pipeline
- database đúng môi trường
- seed topics nếu DB rỗng

Đã có một bài học vận hành quan trọng trong project:

- migrate schema thôi là chưa đủ
- nếu production DB rỗng thì cần seed topics sau deploy

## 15. Tình trạng UX/UI hiện tại

### 15.1. Những khu vực đã được đầu tư nhiều

- `SpeakJoy` call screen
- home screen cho trẻ
- sidebar dashboard
- parent settings
- auth drawer/login dark mode

### 15.2. Các hướng thiết kế đang theo

Thực tế code hiện tại đang nghiêng về:

- playful
- sáng, mềm
- thân thiện với trẻ
- animation-heavy
- ưu tiên mobile-readability đang được cải thiện dần

## 16. Các vấn đề kỹ thuật đã từng xuất hiện

Trong quá trình phát triển đã xuất hiện các nhóm lỗi sau:

- lỗi dark mode contrast
- lỗi mojibake/encoding tiếng Việt
- popup modal bị cắt bởi `overflow`
- production `/topics` rỗng do DB chưa seed
- `kid-bot` crash ở Server Components nếu dữ liệu lỗi
- SpeakJoy báo `audio too soft`
- latency TTS chậm hơn text
- WebSocket gửi config quá sớm trước khi ready

Đa số các lỗi này đã có patch trong codebase hiện tại.

## 17. Rủi ro và điểm cần lưu ý khi phát triển tiếp

### 17.1. Frontend và backend là 2 repo riêng

Khi chỉnh sửa và push cần nhớ:

- commit frontend trong repo `fe`
- commit backend trong repo `be`

### 17.2. AI service có độ phức tạp cao

Đây là vùng rủi ro nhất của hệ thống vì liên quan:

- audio input quality
- network timeout
- provider fallback
- TTS latency
- WebSocket state

### 17.3. Topic data phụ thuộc seed/database

Nếu deploy production sang DB mới mà quên seed:

- `/api/topics` sẽ trả rỗng
- toàn bộ luồng `topics` và `kid-bot` sẽ bị ảnh hưởng

### 17.4. Auth redirect cần khớp domain thật

Đặc biệt với:

- Google OAuth
- cookie secure/domain
- frontend/backend base URL

## 18. Đề xuất roadmap kỹ thuật

### 18.1. Ngắn hạn

- hoàn thiện responsive cho tất cả màn
- làm `topics -> word set -> word practice` liền mạch hơn
- giảm thêm latency TTS cho `SpeakJoy`
- chuẩn hóa empty/error states

### 18.2. Trung hạn

- chuẩn hóa continuous voice architecture cho `SpeakJoy`
- đưa ASR streaming về đúng adapter chuẩn
- cải thiện recording history và analytics

### 18.3. Dài hạn

- multi-device polish
- production observability cho AI flows
- seed/migration/ops tự động vững hơn
- có thể tách AI service độc lập nếu scale cao hơn

## 19. Tóm tắt kỹ thuật ngắn gọn

`Speak Joy` là một hệ thống học tiếng Anh cho trẻ em gồm:

- frontend Next.js nhiều animation, tối ưu trải nghiệm trẻ em và phụ huynh
- backend FastAPI quản lý auth, children, topics, sessions
- AI service FastAPI tích hợp ASR, LLM, TTS cho `SpeakJoy` và `Kid Bot`
- Postgres/Supabase lưu user, child, topic, vocabulary, progress, streak
- topic data được seed từ dataset JSON khi DB chưa có dữ liệu

Nếu cần mô tả một câu:

> Đây là một nền tảng web học nói tiếng Anh cho trẻ em, kết hợp quản trị phụ huynh, dữ liệu chủ đề, và voice AI realtime để tạo trải nghiệm học vừa vui vừa có theo dõi tiến độ.

