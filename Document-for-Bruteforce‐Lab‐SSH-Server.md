Welcome to the bruteforce-lab wiki!
# Build lab ssh-server

![image](https://github.com/user-attachments/assets/62a26e5a-691d-45a6-b9fd-a084476ff4d4)

- Để cập nhật dự án của bạn nhằm khắc phục các lỗi về phiên bản Docker Compose và lỗi liên quan đến việc thay đổi mật khẩu của người dùng testuser, bạn cần thực hiện các bước sau:

**1. Cập nhật tệp docker-compose.yml**
- Đảm bảo rằng máy chủ của bạn đã cài đặt **docker-compose**. Nếu các bạn chưa các bạn có thể tham khảo cách cài đặt: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04.
- Sau khi các bạn đã cài đặt máy chủ của mình các bạn cần kiểm tra bằng cách:
![image](https://github.com/user-attachments/assets/51b3071c-168f-4b5b-a4b3-be6d374390ca)
- Các bạn tạo file **docker-compose.yml**: 
```
version: '3.9'

services:
  ssh-server:
    build: ./ssh-server
    container_name: ssh-server
    ports:
      - "22:22"
    volumes:
      - ssh-data:/var/lib/ssh
    tty: true

  hydra-attacker:
    build: ./hydra-attacker
    container_name: hydra-attacker1
    depends_on:
      - ssh-server
    tty: true
    entrypoint: /bin/bash

volumes:
  ssh-data:
```
![image](https://github.com/user-attachments/assets/eb242301-c05b-4e8c-9667-cddd51de7f4e)

3. **Cập nhật script start.sh để đảm bảo việc tạo người dùng và thay đổi mật khẩu thành công**
- Tạo file **start.sh** sau đó thêm code ở dưới đây:
```
#!/bin/bash

# Tạo thư mục cho SSH
mkdir -p /var/run/sshd

# Tạo người dùng testuser nếu chưa tồn tại
if ! id "testuser" &>/dev/null; then
    useradd -m testuser
fi

# Chọn một mật khẩu ngẫu nhiên từ tệp xato-net-10-million-passwords-10.txt
PASSWORD=$(shuf -n 1 /root/xato-net-10-million-passwords-10.txt)

# Đặt mật khẩu cho người dùng testuser
echo "testuser:$PASSWORD" | chpasswd

# Kiểm tra xem mật khẩu đã được thay đổi thành công chưa
if [ $? -eq 0 ]; then
    echo "Mật khẩu cho user 'testuser' là: $PASSWORD"
else
    echo "Không thể thay đổi mật khẩu cho user 'testuser'."
fi

# Khởi động dịch vụ SSH
/usr/sbin/sshd -D

```
![image](https://github.com/user-attachments/assets/d3e18dc7-1d99-4565-88fc-d6ab0b643429)

**4. Cập nhật Dockerfile để cài đặt các gói cần thiết**
- Thêm các lệnh cài đặt các gói cần thiết cho **PAM và FTP** vào **Dockerfile** trong thư mục **ssh-server/**:
- Tạo file **Dockerfile**:
```
FROM ubuntu:latest

RUN apt-get update && \
    apt-get install -y openssh-server && \
    apt-get clean

COPY start.sh /root/start.sh
COPY xato-net-10-million-passwords-10.txt /root/xato-net-10-million-passwords-10.txt

RUN chmod +x /root/start.sh

CMD ["/root/start.sh"]
```
![image](https://github.com/user-attachments/assets/f57865da-3e3b-437c-8a36-3b1b0eb173f4)

**5. Đảm bảo tệp xato-net-10-million-passwords-10.txt tồn tại**
- Sử dụng câu lệnh này để download file vào bên trong thư mục ssh-server/
```
wget https://raw.githubusercontent.com/danielmiessler/SecLists/master/Passwords/xato-net-10-million-passwords-10.txt -O ftp-server/xato-net-10-million-passwords-10.txt

```

**6. Xây dựng và khởi động các container**
```
docker-compose up --build -d
```
![image](https://github.com/user-attachments/assets/dec7b8dd-0296-4ae0-88ce-05c360050b10)

# Hướng dẫn thực hiện bài lab.
1. Sử dụng câu lệnh để login vào container Kali.
- Ở bước này các bạn sử dụng câu lệnh dưới đây để login vào bên trong container:
```
 docker exec -it ff350fae646e /bin/bash
```
![image](https://github.com/user-attachments/assets/2ca00f6a-6e16-4294-802b-2943a7c8ab43)
2. Kiểm tra từ điển dò mật khẩu: 
- Bước này các bạn kiểm tra từ điển mà các bạn cài đặt chưa?
- Nếu chưa các bạn xem chi tiết tại đây hướng dẫn cách cài đặt: https://github.com/danielmiessler/SecLists
- Sau khi cài đặt ở nội dung trên. Thực hiện câu lệnh này đảm bảo rằng câu lệnh đã được cài đặt:
```
seclists
```
![image](https://github.com/user-attachments/assets/f8be5ce0-722a-4379-8904-059502bed809)


3. Thực hành bài lab

```└─# hydra -l testuser -P /usr/share/seclists/Passwords/xato-net-10-million-passwords-10.txt ssh-server -t 4 ssh -V```

![image](https://github.com/user-attachments/assets/c0e2a4f6-e397-4be4-a5f9-3d817d6b510d)

** Hình ảnh minh họa
