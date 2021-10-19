![](https://i.ibb.co/Pc2247v/Netclicks.png)

# STANDARD TABLES

## Users
| Column Name     | Data Type    | Details           |
|-----------------|--------------|-------------------|
| id              | Int          | Not Null, PK |
| email           | String(255)  | Not Null          |
| first_name       | String(50)   | Not Null          |
| last_name        | String(50)   | Not Null          |
| password        | String(500)   | Not Null          |


## Profiles
| Column Name     | Data Type    | Details                         |
|-----------------|--------------|---------------------------------|
| id             | Int          | Not Null, Primary               |
| user_id      | Int          | Not Null, (FK: references `Users.id`) |
| username        | String(50)          | Not Null |
| profile_img      | String(1000)         |                      |
| kids     | Boolean         | default: false                      |


## Movies
| Column Name     | Data Type    | Details                         |
|-----------------|--------------|---------------------------------|
| id              | Int          | Not Null, Primary               |
| movie_url         | varchar(2000)          | Not Null |
| movie_thumbnail           | string(2000) | Not Null                 |
| name           | string(50)  | Not Null                |
| description       | string(500)  |  Not Null                               |
| year_released| Int |        Not Null                         |
| production | String(100)          | Not Null    |
| maturity_rating     | String(20)          | Not Null   |
| director     | String(100)          | Not Null     |
| cast      | String(500)        | Not Null                        |
| run_time     | String(20)         | Not Null                        |
| rating      | Int        |                      |
| kids      | Boolean        |  default: false                    |

## Genres
| Column Name     | Data Type    | Details                         |
|-----------------|--------------|---------------------------------|
| id              | Int          | Not Null, Primary               |
| genre         | varchar(100)         | Not Null |

Regular
`action/adventure` `anime`
`comedy` `documentary`
`horror` `romance`
`thrillers` `dramas`

Kids
`action/adventure` `funny`
`talking_animals` `mystery`


# JOIN TABLES


## Likes
| Column Name     | Data Type    | Details                          |
|-----------------|--------------|----------------------------------|
| profile_id       | Int          | Not Null, (Fk: references `Profiles.id`) |
| movie_id          | Int          | Not Null, (Fk: references `Movies.id`)   |

## Movies_Category
| Column Name      | Data Type    | Details                          |
|------------------|--------------|----------------------------------|
| movie_id               | Int          |  Not Null, (Fk: references `Movies.id`)             |
| genre_id         | Int  | Not Null  (Fk: references `Genres.id`)                       |

## List_Content
| Column Name      | Data Type    | Details                          |
|------------------|--------------|----------------------------------|
| profile_id               | Int          |  Not Null, (Fk: references `Profiles.id`)            |
| movie_id               | Int          |  Not Null, (Fk: references `Movies.id`)             |