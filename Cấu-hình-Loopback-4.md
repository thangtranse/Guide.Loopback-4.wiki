Hướng dẫn cách cấu hình Loopback 4

1. Cài đặt CLI

```sh
$ npm install -g @loopback/cli
```

2. Sử dụng CLI để tự động tạo project

```sh
lb4 loopback-demo
```
Các bạn hay làm theo hướng dẫn mà CLI yêu cầu đừng bỏ qua bước nào hay tùy chọn nào nhé

3. Cài đặt thêm bộ Watch

```sh
npm install -D tsc-watch
```

Sau khi cài xong, thêm đoạn script bên dưới vào file package.json

```sh
"start:watch": "tsc-watch --target es2017 --outDir ./dist --onSuccess \"node .\"",
```

Bộ này khi cài và cấu hình thành công