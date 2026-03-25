***

```markdown
# Enterprise Document Management System (OpenKM + MySQL)

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Tomcat](https://img.shields.io/badge/Apache_Tomcat-F8DC75?style=for-the-badge&logo=apachetomcat&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white)
![Hibernate](https://img.shields.io/badge/Hibernate-59666C?style=for-the-badge&logo=Hibernate&logoColor=white)

A robust, enterprise-grade Document Management System (DMS) built on the OpenKM core, utilizing Apache Tomcat as the servlet container and a strictly relational MySQL 8.0 database for metadata and version control tracking. 

Designed to serve as a secure, centralized document vault, this architecture is fully prepped to be integrated with external microservices, such as Python/FastAPI RAG analysis pipelines or .NET-based OCR verification systems.

## 🚀 Features
* **True Relational Backend:** Migrated from the default H2 database to a highly scalable MySQL 8.0 instance.
* **Strict Version Control:** Full document lifecycle tracking (Check-in/Check-out, diffing, and rollback).
* **Hibernate ORM Mapping:** Automated DDL generation and dialect matching.
* **Role-Based Access Control (RBAC):** Configured via Spring Security.

---

## 🛠️ Prerequisites
Before cloning this repository, ensure your environment has the following installed:
1.  **Java JDK 1.8 or 11** (Required for OpenKM compatibility).
2.  **Apache Tomcat 9.0.x** (Do not commit your Tomcat folder to version control!).
3.  **MySQL Server 8.0+** & MySQL Workbench.
4.  **MySQL Connector/J** (`mysql-connector-java-8.0.x.jar`).

---

## ⚙️ Installation & Setup Guide

### Step 1: Database Initialization
Open MySQL Workbench and create the empty database vault:
```sql
CREATE DATABASE okmdb DEFAULT CHARACTER SET utf8 DEFAULT COLLATE utf8_bin;
```

### Step 2: Tomcat Configuration
1. Clone this repository to your local machine.
2. Download the MySQL JDBC Driver `.jar` file and place it inside your Tomcat `lib` folder: `C:\apache-tomcat-9.0.x\lib\`
3. Open Tomcat's `conf/context.xml` and inject the database connection pool right before the final `</Context>` tag:

```xml
<Resource name="jdbc/OpenKMDS" auth="Container" type="javax.sql.DataSource"
          maxTotal="100" maxIdle="30" maxWaitMillis="10000"
          driverClassName="com.mysql.cj.jdbc.Driver"
          url="jdbc:mysql://localhost:3306/okmdb?useUnicode=true&amp;characterEncoding=utf8&amp;useSSL=false&amp;serverTimezone=UTC&amp;allowPublicKeyRetrieval=true"
          username="root" password="YOUR_MYSQL_PASSWORD"
          validationQuery="select 1" />
```

### Step 3: The "First Boot" (Table Generation)
We need to force the Hibernate ORM to build the tables from scratch. 
1. Open the configuration file (usually `OpenKM.cfg` in the Tomcat root).
2. Set the DDL property to create:
   ```properties
   hibernate.dialect=org.hibernate.dialect.MySQL5InnoDBDialect
   hibernate.hbm2ddl=create
   ```
3. Start the Tomcat server (`.\catalina.bat run`). Wait ~3 minutes for the tables to generate. **Do not log in yet.**

### Step 4: Inject the Master Admin
Because we built the tables from scratch, the system lacks the default administrator. Execute this SQL script in MySQL Workbench to forge the master key (Password is `admin` in MD5):

```sql
USE okmdb;
INSERT IGNORE INTO OKM_ROLE (rol_id, rol_active) VALUES ('ROLE_ADMIN', 'T'), ('ROLE_USER', 'T');
INSERT IGNORE INTO OKM_USER (usr_id, usr_name, usr_password, usr_email, usr_active) 
VALUES ('okmAdmin', 'Administrator', '21232f297a57a5a743894a0e4a801fc3', 'admin@local.com', 'T');
INSERT IGNORE INTO OKM_USER_ROLE (ur_user, ur_role) VALUES ('okmAdmin', 'ROLE_ADMIN'), ('okmAdmin', 'ROLE_USER');
```

### Step 5: Lock Down the Database ⚠️
**CRITICAL:** Shut down Tomcat. Open `OpenKM.cfg` again and change the Hibernate setting so it doesn't wipe your database on the next reboot:
```properties
hibernate.hbm2ddl=none
```

### Step 6: Launch
Restart Tomcat. Navigate to `http://localhost:8080/OpenKM` and log in:
* **User:** `okmAdmin`
* **Password:** `admin`

---

## 🧪 Validating the Architecture
To ensure the backend is properly wired:
1. Upload a simple text file (`v1.0`).
2. Update the file locally and drag-and-drop it into the OpenKM dashboard over the existing file.
3. Check the **History** tab in the properties panel. You should see `v1.1` successfully tracked by the MySQL database.
```

***