## :busts_in_silhouette: User ~ _users_
```
id VARCHAR(64) NOT NULL UNIQUE,
nickname VARCHAR(255) NOT NULL UNIQUE,
email VARCHAR(320) NOT NULL UNIQUE,
password_hash VARCHAR(64) NOT NULL,
bio VARCHAR(500),
image VARCHAR(2048),
score INT NOT NULL DEFAULT 0,
side INT NOT NULL,
confirmed BOOLEAN NOT NULL DEFAULT false,
scroll_creation_time DateTime
```

## :scroll: Scroll ~ _scrolls_
```
_order_marker INT NOT NULL AUTO_INCREMENT,
id VARCHAR(36) NOT NULL UNIQUE,
author_id VARCHAR(64) NOT NULL,
title VARCHAR(500) NOT NULL,
description TEXT(65535) NOT NULL,
script_func TEXT(65535) NOT NULL,
test_func TEXT(65535) NOT NULL,
side INT NOT NULL,
successful_attempts INT NOT NULL DEFAULT 0,
unsuccessful_attempts INT NOT NULL DEFAULT 0,
bad_reputation BOOLEAN NOT NULL DEFAULT false
```

## :hash: Topic ~ _topics_
```
id VARCHAR(36) NOT NULL UNIQUE,
name VARCHAR(500) NOT NULL,
requests INT NOT NULL DEFAULT 0,
side INT NOT NULL,
PRIMARY KEY (name, side)
```

## :scroll::hash: Scroll_Topic ~ _scroll_topic_
```
scroll_id VARCHAR(36) NOT NULL,
topic_id VARCHAR(36) NOT NULL,
PRIMARY KEY (scroll_id, topic_id)
```

## :eyes: Unique Scroll Visit  ~ _unique_scroll_visits_
```
scroll_id VARCHAR(36) NOT NULL,
user_id VARCHAR(64) NOT NULL,
solution TEXT(65535),
bad_mark BOOLEAN NOT NULL DEFAULT false
```