[English](README.md) · [Français](GUIDE.fr.md) · [Nederlands](GUIDE.nl.md) · **Tiếng Việt**

# Machine Learning with Python

**Kim Phuc Tran** · MADIS · Université de Lille · ENSAIT · GEMTEX

**[Bài giảng · PDF · 167 p.](lecture-notes.pdf)**  ·  [Slide · 298](slides.pdf)  ·  [Chạy trên Colab](https://colab.research.google.com/github/kimphuctran/machine-learning-with-python/blob/master/notebooks/inspection.ipynb)

## Nên kiểm tra những cuộn vải nào?

Mô hình ước tính xác suất một cuộn vải có lỗi là 18%. Bạn có kiểm tra thêm không? Hãy so sánh chi phí bỏ sót lỗi với chi phí kiểm tra không cần thiết.

[Nên kiểm tra những cuộn vải nào?](notebooks/inspection.ipynb)  ·  [Chạy trên Colab](https://colab.research.google.com/github/kimphuctran/machine-learning-with-python/blob/master/notebooks/inspection.ipynb)

## Hướng dẫn đọc

| Trang PDF | Câu hỏi nghiên cứu |
| --- | --- |
| 14–28 | Làm sao tránh rò rỉ dữ liệu kiểm thử khi chọn mô hình? |
| 30–47 | Nên chọn mô hình đối chứng nào và khi nào cần cảnh báo khi chuỗi thời gian thay đổi? |
| 49–71 | Mạng nơ-ron và mô hình ngôn ngữ biểu diễn dữ liệu đầu vào như thế nào? |
| 73–98 | Xác suất ước tính đã đủ tin cậy để hành động chưa? Ai có thể can thiệp? |
| 100–167 | Kiểm tra phép suy diễn, so sánh thước đo và ghi lại cơ sở quyết định. |

## Thực hành

Tính ngưỡng theo chi phí rồi so sánh sáu chính sách kiểm tra trên các lô mô phỏng. Chốt quy tắc trước khi xem các lô kiểm thử.

[Thực hành chuyên sâu](notebooks/doctoral-lab.ipynb)  ·  [Chạy trên Colab](https://colab.research.google.com/github/kimphuctran/machine-learning-with-python/blob/master/notebooks/doctoral-lab.ipynb)

Notebook chính có 129 phép kiểm tra số bắt buộc. Ví dụ CNN tùy chọn cần TensorFlow.

## Chạy trên máy

Mở môi trường Python 3.12 mới trong thư mục của kho. Chạy lần lượt từ ô đầu tiên. Tài liệu PDF và notebook dùng tiếng Anh.

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

[Trang học thuật](https://sites.google.com/view/kim-phuc-tran)  ·  [Python for Research](https://github.com/kimphuctran/python-for-research)
