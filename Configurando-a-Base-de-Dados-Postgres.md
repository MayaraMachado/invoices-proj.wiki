Segue o script inicial para criar as tabelas Invoices e Users que serão utilizadas pela aplicação. Lembrando que esse script não cria um usuário, para isso você deve criar através da API.

```sql

CREATE DATABASE postgres;

CREATE TABLE public.invoices (
	id serial NOT NULL,
	reference_month int4 NOT NULL,
	reference_year int4 NOT NULL,
	"document" varchar(14) NOT NULL,
	description varchar(256) NOT NULL,
	amount numeric(16,2) NOT NULL,
	is_active int2 NOT NULL,
	created_at timestamp NOT NULL,
	deactivated_at timestamp NULL,
	CONSTRAINT invoices_pkey PRIMARY KEY (id)
);

CREATE TABLE public.users (
	id serial NOT NULL,
	email varchar(300) NOT NULL,
	"password" varchar(300) NOT NULL,
	is_active int2 NOT NULL,
	created_at timestamp NOT NULL,
	deactivated_at timestamp NULL,
	CONSTRAINT users_email_key UNIQUE (email),
	CONSTRAINT users_pkey PRIMARY KEY (id)
);


INSERT INTO public.invoices (reference_month,reference_year,"document",description,amount,is_active,created_at,deactivated_at) VALUES 
(6,2020,'KIJ875','short description',55.00,0,'2020-08-01 14:14:50.369','2020-08-01 15:26:51.665')
,(2,2020,'DAK998','one description',0.00,0,'2020-08-01 14:28:35.149','2020-08-01 15:56:02.914')
,(8,2020,'LKM002','short description',50.00,1,'2020-08-01 16:11:32.653',NULL)
,(7,2020,'JIL963','short description',45.00,1,'2020-08-01 16:11:37.561',NULL)
,(8,2020,'MPO320','short description',20.00,1,'2020-08-01 16:11:41.685',NULL)
,(2,2020,'MNN547','short description',20.63,1,'2020-08-01 16:11:45.325',NULL)
,(9,2020,'PLO021','short description',20.63,1,'2020-08-01 16:11:49.653',NULL)
,(9,2020,'YEW365','short description',20.63,1,'2020-08-01 16:11:54.744',NULL)
,(9,2020,'MBV652','short description',29.63,1,'2020-08-01 16:12:04.887',NULL)
,(3,2015,'EWS140','another short description',15.21,1,'2020-08-01 14:21:44.225',NULL)
;
INSERT INTO public.invoices (reference_month,reference_year,"document",description,amount,is_active,created_at,deactivated_at) VALUES 
(9,2020,'PLK966','some description',29.63,1,'2020-08-02 16:11:47.158',NULL)
,(6,2020,'ZYW019','short description',55.00,0,'2020-08-01 14:13:13.882','2020-08-02 16:32:56.383')
,(8,2019,'BHQ341','short description',55.00,1,'2020-08-01 16:11:27.480',NULL)
;
```