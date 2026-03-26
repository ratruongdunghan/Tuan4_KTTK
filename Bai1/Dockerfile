# Sử dụng node:18 làm base image như yêu cầu
FROM node:18

# Tạo thư mục làm việc trong container
WORKDIR /app

# Copy file server.js vào container
COPY server.js .

# Thông báo container sẽ lắng nghe ở cổng 3000
EXPOSE 3000

# Lệnh để chạy ứng dụng
CMD ["node", "server.js"]