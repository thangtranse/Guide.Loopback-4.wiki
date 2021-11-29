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

### 2. Cấu hình Commit theo chuẩn với CommitLint

#### 2.1 Cài đặt CommitLint

```sh
npm install --save-dev @commitlint/{config-conventional,cli}
```

#### 2.2 Setup Husky bắt event commit message

```sh
npx husky add .husky/commit-msg ""
```

#### 2.3 Mở file .husky/commit-msg và sửa lại nội dung như sau:

```sh
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

npx --no-install commitlint --edit "$1"
```

#### 2.3 Tạo file `.commitlintrc.js` ở root path với nội dung sau:

```sh
module.exports = {extends: ['@commitlint/config-conventional']};
```

#### 2.4 Commit theo rule mặc định:

```sh
type(scope?): subject
```

Trong đó `type` ở trên có thể là:
- `build`: Changes that affect the build system or external dependencies (example scopes: gulp, broccoli, npm)
- `ci`: Changes to our CI configuration files and scripts (example scopes: Gitlab CI, Circle, BrowserStack, SauceLabs)
- `chore`: add something without touching production code (Eg: update npm dependencies)
- `docs`: Documentation only changes
- `feat`: A new feature
- `fix`: A bug fix
- `perf`: A code change that improves performance
- `refactor`: A code change that neither fixes a bug nor adds a feature
- `revert`: Reverts a previous commit
- `style`: Changes that do not affect the meaning of the code (Eg: adding white-space, formatting, missing semi-colons, etc)
- `test`: Adding missing tests or correcting existing tests

Và `subject` là nội dung của commit

Tham khảo link: [everythingisblank.iamtrungbui.com](https://everythingisblank.iamtrungbui.com/git/commit-message-format)