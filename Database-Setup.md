# Database Setup

For all data, Cassandra has been setup.

# Table Creation code


```
CREATE KEYSPACE IF NOT EXISTS chatStore WITH REPLICATION = { 'class' : 'SimpleStrategy', 'replication_factor' : '3' };


CREATE TABLE chatStore.messages (
    message_id int PRIMARY KEY,
    message_from int,
    message_to int,
    content text,
    created_at timestamp
);

CREATE TABLE chatStore.groupMessages (
    channel_id int,
    message_id int PRIMARY KEY,
    user_id int,
    content text,
    created_at timestamp
);

```

