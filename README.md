# SQL Code

# Movie System Database

## DDL - Create

```sql
create database movie_system;

create table users
(
    id           int primary key,
    name         varchar(20) not null,
    email        varchar(20) unique,
    phone_number varchar(10) not null,
    is_kid       boolean     not null default false
);

create table trailer
(
    id        int primary key,
    video_URL varchar(500) not null unique
);

create table director
(
    id   int primary key,
    name varchar(20)  not null,
    bio  varchar(200) not null
);

create table movie
(
    id              int primary key,
    name            varchar(100) not null,
    description     varchar(200) not null,
    production_year datetime     not null,
    director_id     int,
    foreign key (director_id) references director (id),
    trailer_id      int,
    foreign key (trailer_id) references trailer (id)
);

create table my_list
(
    user_id  int,
    foreign key (user_id) references users (id),
    movie_id int,
    foreign key (movie_id) references movie (id)
);
```

---

## DML - Insert

```sql
insert into users values(1, 'Ahmed Ali', 'ahmed@gmail.com', '0501234567', 0);
insert into users values(2, 'Sara Salem', 'sara@gmail.com', '0559876543', 0);
insert into users values(3, 'Khalid Fahad', 'khalid@gmail.com', '0541112223', 1);
insert into users values(4, 'Noura Saad', 'noura@gmail.com', '0563334445', 0);
insert into users values(5, 'Fahad Mona', 'fahad@gmail.com', '0595556667', 1);

insert into director values(1, 'Chris Columbus', 'Director of first Harry Potter and Home Alone');
insert into director values(2, 'Pete Docter', 'Chief Creative Officer at Pixar');
insert into director values(3, 'Patrick Johnson', 'Director of Baby Day Out');
insert into director values(4, 'Bob Peterson', 'Director and voice actor at Pixar');
insert into director values(5, 'Ronnie Carmen', 'Co-director of Inside Out');

insert into trailer values(1, 'https://netflix.com/trailer/hp1');
insert into trailer values(2, 'https://netflix.com/trailer/home_alone');
insert into trailer values(3, 'https://netflix.com/trailer/inside_out');
insert into trailer values(4, 'https://netflix.com/trailer/baby_day_out');
insert into trailer values(5, 'https://netflix.com/trailer/up');

insert into movie values(1, 'Harry Potter', 'A boy discovered he is a wizard', '2001-01-01', 1, 1);
insert into movie values(2, 'Home Alone', 'A boy defends his home', '1990-01-01', 1, 2);
insert into movie values(3, 'Inside Out', 'Young girl emotions', '2015-01-01', 2, 3);
insert into movie values(4, 'Baby Day Out', 'A baby explores the city', '1994-01-01', 3, 4);
insert into movie values(5, 'Up', 'Old man travels with balloons', '2009-01-01', 4, 5);

insert into my_list values(1, 1);
insert into my_list values(3, 3);
insert into my_list values(5, 4);
insert into my_list values(2, 2);
insert into my_list values(4, 5);
```

---

## DQL - Select

```sql
select * from users;
select * from trailer;
select * from director;
select * from movie;
select * from my_list;
```

---

## DML - Update

```sql
update users set phone_number = '0509998887' where id = 1;
update users set is_kid = false where id = 5;

update trailer set video_url = 'https://netflix.com/trailer/hp1_4k' where id = 1;
update trailer set video_url = 'https://netflix.com/trailer/up_final_version' where id = 5;

update director set bio = 'Master of animation and emotional storytelling at Pixar.' where id = 2;
update director set name = 'Christopher J. Nolan' where id = 1;

update movie set description = 'The legendary story of the boy who lived.' where id = 1;
update movie set production_year = '2010-01-01' where id = 5;

update my_list set movie_id = 2 where user_id = 1 and movie_id = 1;
update my_list set movie_id = 5 where user_id = 3 and movie_id = 3;
```

---

## DML - Delete

```sql
delete from my_list where user_id = 2 and movie_id = 2;
```
