## 📌 ERD 다이어그램 (이미지)
> <img width="507" height="717" alt="mongodb_erd_clean_style" src="https://github.com/user-attachments/assets/20152618-1040-4167-b7f7-8d1581904074" />

--- 

## 📌 ERD 다이어그램 (Mermaid)
```mermaid
erDiagram
    USER {
        string _id
        string email
        string password
        string name
        string phone
        string address
        string type
        string loginType
        object image
        object extra
        date createdAt
        date updatedAt
    }

    PRODUCT {
        string _id
        number seller_id
        string name
        number price
        number quantity
        number shippingFees
        boolean show
        boolean active
        array mainImages
        object extra
        date createdAt
        date updatedAt
    }

    ORDER {
        string _id
        number user_id
        object user
        array products
        object address
        string memo
        string state
        object cost
        date createdAt
        date updatedAt
    }

    CART {
        string _id
        number user_id
        number product_id
        number quantity
        object product
        date createdAt
        date updatedAt
    }

    BOOKMARK {
        string _id
        number user_id
        object user
        string type
        number target_id
        string memo
        date createdAt
        date updatedAt
    }

    NOTIFICATION {
        string _id
        string type
        number target_id
        object user
        object extra
        boolean isRead
        string channel
        date createdAt
        date updatedAt
    }

    REVIEW {
        string _id
        number order_id
        number product_id
        number user_id
        object user
        number rating
        string content
        object extra
        date createdAt
    }

    POST {
        string _id
        object user
        string title
        string content
        object product
        number views
        date createdAt
        date updatedAt
    }

    %% 관계 정의
    USER ||--o{ PRODUCT : "판매"
    USER ||--o{ ORDER : "주문"
    USER ||--o{ CART : "담기"
    USER ||--o{ BOOKMARK : "북마크"
    USER ||--o{ NOTIFICATION : "알림"
    USER ||--o{ REVIEW : "작성"
    USER ||--o{ POST : "작성"

    PRODUCT ||--o{ ORDER : "포함"
    PRODUCT ||--o{ CART : "담김"
    PRODUCT ||--o{ REVIEW : "리뷰됨"
    PRODUCT ||--o{ NOTIFICATION : "관련됨"
```

