Hướng dẫn cấu hình Husky cho project. Vì project đã được cài đặt sẵn lint, prettier, eslint nên chỉ cần cài đặt thêm Husky để nâng cao chất lượng làm việc nhóm lên thôi. Nếu các bạn dev một mình thì có thể khỏi cần thiết lập phần này.

### 1. Cài đặt Husky

#### 1.1 Cài đặt thư viện
```sh
npm install --save-dev husky
```
hoặc

```sh
yarn add --dev husky
```

#### 1.2 Cấu hình Husky cho dự án

```sh
npx husky install
```

#### 1.3 Cấu hình Husky pre-commit

Mỗi lần commit husky sẽ thực hiện chạy câu lệnh `yarn lint:fix` nếu không có lỗi sẽ được thực hiện tiếp

```sh
npx husky add .husky/pre-commit "yarn lint:fix"
```

#### 1.4 Cấu hình cài đặt tự động husky

Các bạn vào file `package.json` thêm đoạn này vào `scripts`

```sh
"scripts": {
  ...
  "postinstall": "husky install"
}
```

#### 1.5 Hoàn tất các bạn commit code lên để xem kết quả nhé

