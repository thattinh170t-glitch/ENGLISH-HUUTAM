STUDY4 OFFLINE – KHUNG HTML (1 file dùng cho mọi test)

CẤU TRÚC THƯ MỤC
  index.html        <- bộ khung (chỉ thay file này khi có bản sửa lỗi)
  serve.py          <- server cục bộ
  start.bat         <- Windows: bấm đúp để chạy
  start.sh          <- Mac/Linux: ./start.sh
  test1/
    toeic-test-data.json
    audios/*.mp3
  test2/ ...        <- tên thư mục tuỳ ý, miễn có 1 file .json + thư mục audios/

CÁCH CHẠY
  Bấm đúp start.bat (hoặc: python serve.py) -> trình duyệt tự mở http://localhost:8000
  Hoặc dùng server khác:  python -m http.server 8000  (khi đó đặt tên thư mục là test1, test2, ...
  hoặc tạo tests.json: ["tên-thư-mục-1","tên-thư-mục-2"])

JSON hợp lệ: mảng bài {part,pid,title,audio,file,items:[{time,en,vi}]}
  (cũng đọc được dạng {problems:[... subs:[...] ]} của Test 3, 4 cũ).
Menu chọn Test nằm ở đầu sidebar. Tiến độ "done" lưu riêng từng thư mục.
