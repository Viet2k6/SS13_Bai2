@Id dùng để xác định khóa chính cho mỗi Entity, giúp Hibernate phân biệt và quản lý từng bản ghi trong database. Nếu không có, Hibernate không biết record nào là duy nhất nên sẽ báo lỗi.

Dùng annotation @Table(name = "ten_bang") để đặt tên bảng theo ý muốn