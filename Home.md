Welcome to the dlapplications.github.io wiki!
## FAQ:
#### 1. Làm thế nào để hiện công thức toán trên post?
Trong phần front-matter của một post thêm property "math: true".
#### 2. Làm thế nào ẩn một post trên webpage khi trong giai đoạn review?
Trong phần front-matter của một post thêm property "hidden: true".
#### 3. Làm thế nào để thêm chức năng comment cho post?
Trong phần front-matter của một post thêm property "comment: true".

### 4. Quản lý issue như thế nào cho hiệu quả ?
Mỗi series nên dùng một "task_control" issue để quản lý. 
Trong issue này sẽ bao gồm tất cả các issue nhỏ, đặt dưới dạng task.
bên cạnh mỗi task là đường link dẫn tới issue tương ứng 

Ví dụ:

##### All Task

- [ ] Task 1 : https://github.com/dlapplications/dlapplications.github.io/issues/18
- [ ] Task 2 : https://github.com/dlapplications/dlapplications.github.io/issues/18

```
Cú pháp được dùng 

## All Task

- [ ] Task 1 : https://github.com/dlapplications/dlapplications.github.io/issues/18
- [ ] Task 2 : https://github.com/dlapplications/dlapplications.github.io/issues/18
```

Khi một task nhỏ đã xong sẽ close lại.

##### All Task

- [x] Task 1 : https://github.com/dlapplications/dlapplications.github.io/issues/18
- [ ] Task 2 : https://github.com/dlapplications/dlapplications.github.io/issues/18

Cú pháp được dùng 

```
## All Task

- [x] Task 1 : https://github.com/dlapplications/dlapplications.github.io/issues/18
- [ ] Task 2 : https://github.com/dlapplications/dlapplications.github.io/issues/18
```

Khi một issue cần phải chia nhỏ ra có thể viết như sau.
Theo kinh nghiệm chỉ nên chia ra tối đa thành 3 tầng. 

## All Task

- [ ] Task 1 : 
- [ ] Task 2 : 
    - [ ] Task 2.1 :
    - [ ] Task 2.2 :
        - [ ] Task 2.2.1 : 
        - [ ] Task 2.2.2 :

Cú pháp 

```
## All Task

- [ ] Task 1 : 
- [ ] Task 2 :
    - [ ] Task 2.1 :
    - [ ] Task 2.2 :
        - [ ] Task 2.2.1 :
        - [ ] Task 2.2.2 :
``` 



