# QuickBite Payment Service

Bài 3: CI tuần tự và Job Isolation. Java 21, Spring Boot, Gradle Wrapper.

Pipeline có đúng 2 job: `test` → `build`. `build` dùng `needs: test`, chỉ chạy khi toàn bộ test thành công. Mỗi job checkout, setup Java 21 và cấp quyền Gradle Wrapper riêng vì runner độc lập. Không dùng `always()` hay `continue-on-error` để bỏ qua lỗi test.

Unit test kiểm tra số tiền hợp lệ, số 0, số âm và null. Test Spring Boot context xác minh ứng dụng khởi động bằng fallback H2, không cần PostgreSQL trong CI. Môi trường thật cấu hình PostgreSQL qua `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`. Không đặt mật khẩu thật trong repository.

Build chạy `./gradlew bootJar --no-daemon`, upload toàn bộ `build/libs/` thành `payment-service-artifact`, lưu 3 ngày. Nếu không có file, upload báo lỗi.

## Chạy cục bộ

```bash
chmod +x ./gradlew
./gradlew test
./gradlew bootJar
java -jar build/libs/payment-service-0.0.1-SNAPSHOT.jar
```

## Tài liệu

- [Job isolation: mỗi job dùng runner mới](https://docs.github.com/en/actions/how-tos/write-workflows/choose-where-workflows-run/choose-the-runner-for-a-job)
- [needs: job phụ thuộc phải thành công](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#jobsjob_idneeds)

## Kiểm chứng trên GitHub Actions

- [Run kiểm chứng test fail → build skipped](https://github.com/pgtrunghd/quickbite-payment-service/actions/runs/49575374430): cố tình đổi số tiền kỳ vọng từ `10.01` thành `99.99`. Job test thất bại, job build bị bỏ qua và không có artifact. Commit tiếp theo sửa lại kỳ vọng đúng.
- Xem [Actions](https://github.com/pgtrunghd/quickbite-payment-service/actions) để mở run thành công sau khi sửa; tải `payment-service-artifact` trong phần Artifacts.
