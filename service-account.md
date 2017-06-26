```sql
Drop table IF EXISTS account;
CREATE TABLE `account` (
	account_id      VARCHAR(20) PRIMARY KEY NOT NULL,
	password        VARCHAR(25) NOT NULL COLLATE 'utf8_unicode_ci',
	account_name    VARCHAR(11) NOT NULL COLLATE 'utf8_unicode_ci',
	sex             VARCHAR(1) NOT NULL COLLATE 'utf8_unicode_ci',
	birthday        VARCHAR(10) NOT NULL COLLATE 'utf8_unicode_ci',
	phone_number    VARCHAR(11) NOT NULL COLLATE 'utf8_unicode_ci',
	email           VARCHAR(250) NOT NULL COLLATE 'utf8_unicode_ci',
	create_time TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
	create_by VARCHAR(10) NOT NULL DEFAULT '-1' COLLATE 'utf8_unicode_ci',
	update_time TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP,
	update_by VARCHAR(10) NOT NULL DEFAULT '-1' COLLATE 'utf8_unicode_ci',
	PRIMARY KEY (account_id)
)
COLLATE='utf8_unicode_ci'
ENGINE=InnoDB
;

DROP TABLE IF EXISTS address;

CREATE TABLE address
(
  id            BIGINT(20) PRIMARY KEY NOT NULL,
  name          VARCHAR(20),
  phone         VARCHAR(20),
  country       VARCHAR(255),
  province      VARCHAR(255),
  city          VARCHAR(255),
  street1       VARCHAR(255),
  street2       VARCHAR(255),
  account_id    VARCHAR(20),
  create_time TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  create_by VARCHAR(10) NOT NULL DEFAULT '-1' COLLATE 'utf8_unicode_ci',
  update_time TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP,
  update_by VARCHAR(10) NOT NULL DEFAULT '-1' COLLATE 'utf8_unicode_ci',
);
```