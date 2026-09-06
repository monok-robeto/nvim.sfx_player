Cảm ơn gợi ý nhé.

Về kỹ thuật thì MPD làm được hết, mình có kiểm tra trước khi trả lời. Client nối
qua local socket còn add được file theo đường dẫn tuyệt đối, nên kể cả case mở
một file lẻ từ nvim-tree để nghe thử cũng chạy ngon. Mình từ chối vì lý do khác.

Khác biệt nằm ở chỗ mỗi bên gắn vào đâu.

mpv gắn vào đúng một mình plugin. Plugin sinh ra nó bằng jobstart, nói chuyện qua
một socket đặt ở file tạm mà không ai khác biết. Âm lượng, trạng thái pause, danh
sách bài đều là của riêng tiến trình đó. Đóng popup thì plugin giết luôn tiến
trình, sạch sẽ, không sót gì lại.

MPD thì gắn vào cả một hệ sinh thái. Nó là daemon chạy nền, ncmpcpp, waybar, app
điện thoại cắm vào cùng lúc được và tất cả chia nhau một trạng thái chung. Đó là
điểm mạnh thật sự của MPD, nhưng cũng chính là cái giá nếu plugin này nhảy vào:

- Âm lượng là mixer chung. Bấm giảm âm trong nvim là giảm luôn cái bạn đang nghe,
  và nó giữ nguyên mức đó sau khi đóng popup.
- Queue thuộc về daemon. Đang nghe dở một album mà mở một file để audit là hàng
  đợi bị chen ngang.
- Cờ shuffle với repeat là toàn cục, đổi trong nvim thì client khác đổi theo.
- Đóng popup thì xử sao cũng dở. Để nhạc chạy tiếp là trái mô hình, mà gửi stop
  thì vô duyên vì biết đâu bạn đã nghe từ trước khi mở nvim.

Thêm nữa MPD không thay thế sạch được mpv, nên mình sẽ phải nuôi song song hai
backend mãi mãi, đồng thời đổi một dependency cài xong dùng luôn lấy một service
phải cấu hình và giữ chạy.

Mô hình mình muốn giữ đơn giản thôi: một tab terminal đang mở popup chính là cái
music player, đóng tab là xong.

Nếu bạn đã quen MPD rồi thì thật lòng ncmpcpp hay rmpc phục vụ bạn tốt hơn nhiều
so với những gì mình viết được ở đây. Còn ai muốn làm một MPD client dùng lại
giao diện popup này thì mình rất hoan nghênh, chỉ là để nó thành plugin riêng.

Tài liệu, trích sẵn đoạn liên quan:

https://mpd.readthedocs.io/en/latest/protocol.html#command-add
"Clients that are connected via local socket may add arbitrary local files
(URI is an absolute path)."

https://mpd.readthedocs.io/en/latest/protocol.html#command-idle
"playlist: the queue (i.e. the current playlist) has been modified"
"mixer: the volume has been changed"
"options: options like repeat, random, crossfade, replay gain"
