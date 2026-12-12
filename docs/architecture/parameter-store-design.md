# Thiết kế cây Parameter Store

| Thư mục | Nội dung |
|---|---|
| `/app/dev/database/` | host, port, username, password |
| `/app/dev/api/` | base_url, timeout |
| `/app/dev/security/` | jwt_secret |
| `/app/staging/`, `/app/prod/` | cấu trúc tương tự dev |

| Tham số | Loại | Ghi chú |
|---|---|---|
| `/app/{env}/database/host` | String | |
| `/app/{env}/database/port` | String | |
| `/app/{env}/database/username` | SecureString | KMS |
| `/app/{env}/database/password` | SecureString | KMS |
| `/app/{env}/api/base_url` | String | |
| `/app/{env}/api/timeout` | String | |
| `/app/{env}/security/jwt_secret` | SecureString | KMS |

Quy ước: tên dạng `/app/{env}/{nhóm}/{khóa}`, `env` ∈ {dev, staging, prod}; mọi tài nguyên gắn tag `Project=ConfigManagement`, `Owner=DamDucHoang`. Giá trị demo là dữ liệu giả.
