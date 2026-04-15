Nguyên nhân vẫn bị lỗi:
Code bị sai thứ tự: BindingResult phải đứng ngay sau object @Valid
Spring sẽ hiểu:
Không có BindingResult đi kèm @Valid
→ ném exception ngay lập tức
→ trả về 400
→ KHÔNG chạy vào if()