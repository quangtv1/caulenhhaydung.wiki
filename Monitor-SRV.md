* Giám sát hệ thống SRV real time chạy web (2-SRV)
  - Trang chủ:  [http://nuce.edu.vn:19999](http://nuce.edu.vn:19999).
  - Các trang của Khoa bộ môn:  [http://srv-bomon.nuce.edu.vn:19999](http://srv-bomon.nuce.edu.vn:19999).
* Thông tin cấu hình chi tiết:  https://github.com/quangtv1/caulenhhaydung

CREATE DATABASE khcn_new CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
FLUSH PRIVILEGES;

CREATE USER 'khcn_new'@'localhost' IDENTIFIED BY 'shggSF4#2';
GRANT ALL PRIVILEGES ON khcn_new.* TO 'khcn_new'@'localhost';
FLUSH PRIVILEGES;

SET PASSWORD FOR 'khcn_new'@'localhost' = PASSWORD('shggSF4#2');
FLUSH PRIVILEGES;

mysql -u khcn_new -p -h localhost khcn_new < /home/nginx/domains/khcn.nuce.edu.vn/database.sql

* Danh sách các Website đang chạy trên SRV centos:
> 1. nuce.edu.vn
> 1. bmcau.nuce.edu.vn
> 1. bmcdnm.nuce.edu.vn
> 1. bmchkc.nuce.edu.vn
> 1. bmthicong.nuce.edu.vn
> 1. bmthxd.nuce.edu.vn
> 1. bmtracdia.nuce.edu.vn
> 1. bomoncau.nuce.edu.vn
> 1. congdoan.nuce.edu.vn
> 1. congtrinhbien.nuce.edu.vn
> 1. ctsv.nuce.edu.vn
> 1. cuusinhvien.nuce.edu.vn
> 1. gcei.nuce.edu.vn
> 1. htqt.nuce.edu.vn
> 1. icet.nuce.edu.vn
> 1. khcn.nuce.edu.vn
> 1. ktht.nuce.edu.vn
> 1. ktqh.nuce.edu.vn
> 1. pfiev.nuce.edu.vn
> 1. stce.nuce.edu.vn
> 1. tuyensinh2.nuce.edu.vn
> 1. vlxd.nuce.edu.vn
# ![alt](https://lh5.googleusercontent.com/n3EUOmZC9T8bvUvW1KAe5Pjk0qh-W0uJ-PX7TjZNAYhDtPHSjj99YreJDrVq1hKDdrp00upwBqqm9v3V_GhR=w2460-h1394-rw)