```mermaid
erDiagram
    USER ||--o{ SESSION : memiliki
    USER ||--o{ OTP : menerima
    USER ||--o{ PASSWORD_RESET : meminta
    USER ||--|| ROLE : memiliki

    USER {
        int id PK
        string name
        string email
        string password_hash
        string phone
        boolean is_verified
        datetime created_at
    }

    ROLE {
        int id PK
        string role_name
    }

    SESSION {
        int id PK
        int user_id FK
        string access_token
        string refresh_token
        datetime expired_at
        datetime created_at
    }

    OTP {
        int id PK
        int user_id FK
        string otp_code
        datetime expired_at
        boolean is_used
    }

    PASSWORD_RESET {
        int id PK
        int user_id FK
        string reset_token
        datetime expired_at
        boolean is_used
    }
```