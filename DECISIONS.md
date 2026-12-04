# Quyết định kỹ thuật

## Nền Chromium và CI

- Chọn Chromium Android `158.0.8127.42`: [Version History](https://versionhistory.googleapis.com/v1/chrome/platforms/android/channels/stable/versions/all/releases?filter=endtime%3Dnone&order_by=starttime%20desc&page_size=10) ghi nhận stable đang phục vụ khoảng 24,875% khi tra cứu; các bản mới hơn trong kết quả khi đó ở mức 0,25%. Đã đối chiếu tag, commit, `chrome/VERSION` và [tài liệu build tại commit đã ghim](https://chromium.googlesource.com/chromium/src/+/52bdd21723d5db0c9ab11716d38feac74828cf84/docs/android_build_instructions.md). Đánh giá lại pin theo stable và thông báo bản vá trước khi phát APK.
- Dùng cây nguồn đầy đủ lấy qua Git và `gclient`, giữ Kiwi Chromium 105 làm tham chiếu. Không dùng workflow build ngoài của Kiwi, không mang khóa ký, API key hay thành phần độc quyền sang.
- Thử build thủ công trên runner miễn phí Ubuntu x64 của repo public. Mở rộng vùng build bằng action ghim theo SHA, rồi đo dung lượng thực thay vì giả định runner có 124 GB. Cho phép công khai log và APK baseline ký debug, không dùng khóa nội bộ hoặc đưa log thiết bị lên CI. Không build trên host ARM64. Repo private có thể dùng runner riêng qua `CHROMIUM_RUNNER_LABEL`.

- [Lượt CI đầu](https://github.com/AweYuki/aweyuki_browser/actions/runs/45027367179) đạt 101 GiB trống và tải xong cây nguồn, nhưng hook DevTools dừng vì thiếu `python3_bin_reldir.txt`. Workflow gọi `ensure_bootstrap` và kiểm tra Python của `depot_tools` trước khi chạy hook, không bật lại tự cập nhật hoặc đổi commit đã ghim.
- [Lượt CI thứ hai](https://github.com/AweYuki/aweyuki_browser/actions/runs/45029200804) chạy qua hooks và `gn gen`, nhưng Siso thiếu `v8/tools/builtins-pgo/profiles/x64.profile`. Bật `checkout_pgo_profiles` để các hook upstream tải profile đúng revision; giữ cấu hình tối ưu hóa của baseline.
- [Lượt CI thứ ba](https://github.com/AweYuki/aweyuki_browser/actions/runs/45030521416) biên dịch tới 58.759/115.416 tác vụ trước khi chạm giới hạn 6 giờ; không có APK. Thử Ninja + `ccache` thay vì lưu toàn bộ cây build. Dừng biên dịch sau 5 giờ để lưu cache giới hạn 7 GB. Cache chỉ giữ kết quả C/C++ phù hợp, không giữ Java, Rust hoặc link; cần xác minh số hit và tiến độ ở lượt tiếp theo trước khi kết luận cách này đủ.
- [Checkpoint đầu](https://github.com/AweYuki/aweyuki_browser/actions/runs/46783639675) dừng ở khoảng 56.117/90.341 tác vụ Ninja và lưu 148.724.058 byte. Chỉ 7.459/44.858 lượt gọi compiler đủ điều kiện cache. Lượt tiếp giữ nguyên khóa restore và bật thống kê chi tiết để đo khả năng tái sử dụng và lý do bỏ qua cache; không coi checkpoint là APK.
- [Lượt khôi phục cache](https://github.com/AweYuki/aweyuki_browser/actions/runs/46823530575) có 7.459 hit, nhưng không thể cache 37.846 lượt gọi do Clang modules và dừng ở 56.568/90.341 tác vụ. Thử `use_clang_modules = false` để dùng header theo cách thông thường, không bật cache sloppiness. Thay đổi GN tự tạo không gian cache mới; giữ PGO và các cơ chế bảo vệ. Dùng cùng GN args cho các so sánh baseline và bản thử.
- [Lượt tắt Clang modules](https://github.com/AweYuki/aweyuki_browser/actions/runs/46872486143) cache được 37.500/37.520 lượt gọi compiler (99,95%), nhưng action không lưu được cache 2,3 GB vì hết chỗ trên phân vùng tạm mặc định. Chuyển thư mục tạm của runner public sang ổ build, kiểm tra dung lượng cache trước khi upload và xác minh khóa cache qua API sau khi lưu; không dựa vào trạng thái xanh của action.
- [Lượt dùng cache 5,37 GB](https://github.com/AweYuki/aweyuki_browser/actions/runs/47222735916) dùng lại 66.853 kết quả nhưng dừng vì header `components/paint_preview/buildflags/buildflags.h` chưa được sinh khi build Android WebApps. Chạy riêng target sinh header trước khi biên dịch APK, không sửa source upstream hoặc đổi khóa cache.

## Cổng còn mở

| Hạng mục | Trạng thái và lựa chọn |
|---|---|
| Baseline ARM64 | Chưa có APK được xác minh. Workflow public thử runner miễn phí; cần máy Android ARM64 thật để chạy smoke test khi có APK. |
| Profile | Chưa thử. Dùng profile thường riêng của Chromium, không thay bằng ẩn danh hoặc chỉ phân vùng cookie theo site. Cờ `kAndroidMultiprofile` mặc định tắt tại revision này; cần kiểm tra vòng đời trên máy thật trước khi thêm UI. |
| MV3 local | Chưa thử. Revision tách hỗ trợ extension core của Desktop Android khỏi Android thông thường. Chỉ thêm luồng chọn và xác nhận gói local khi runtime, installer và ranh giới quyền đã được kiểm chứng. |
| Chrome Web Store | Chưa xác lập đường cài được hỗ trợ cho Android bên thứ ba. [Hướng dẫn của Google](https://support.google.com/chrome_webstore/answer/2664769) cho điện thoại là Add to Desktop. Nếu không qua cổng, ghi không đạt và tiếp tục mốc MV3 local riêng; không giả danh desktop hoặc bỏ xác minh. |
| MV2 | Chưa thử. Chỉ xét nếu còn runtime được hỗ trợ trên revision vá; không hạ Chromium hoặc khôi phục đường đã bị gỡ. |
| ShardBrowser | Chưa phân tích engine. Launcher desktop cho thấy cơ chế thư mục riêng theo profile; chưa có mẫu định danh để kiểm chứng tracker hoặc quyền website trong engine. Không lấy engine làm phụ thuộc. |
| Hiệu năng | Chưa đo. Ưu tiên PSS, dung lượng APK và độ mượt, theo thứ tự đó. Chốt ngưỡng sau khi có baseline; không tối ưu bằng cách tắt sandbox hay site isolation. |
