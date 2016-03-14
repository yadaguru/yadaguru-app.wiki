##users
```
  id            SERIAL PRIMARY KEY  NOT NULL,
  phone_number  CHAR(10)            NULL
  confirm_code  CHAR(6)             NULL
  personal_code CHAR(6)             NULL
  sponsor_code  TEXT                NULL
```

##schools
```
  id        SERIAL PRIMARY KEY             NOT NULL
  user_id   INT    REFERENCES users (id)   NOT NULL
  name      TEXT                           NOT NULL
  due_date  DATE                           NOT NULL
  is_active BOOLEAN                        NOT NULL DEFAULT TRUE
```

##reminders 
(user's generated reminders)
```
  id            SERIAL  PRIMARY KEY              NOT NULL
  school_id     INT     REFERENCES schools (id)  NOT NULL
  user_id       INT     REFERENCES users (id)    NOT NULL
  timeframe     TEXT                             NOT NULL  *
  due_date      DATE                             NOT NULL  **
  name          TEXT                             NOT NULL
  message       TEXT                             NOT NULL
  detail        TEXT                             NOT NULL
  late_message  TEXT                             NOT NULL  ***
  late_detail   TEXT                             NOT NULL  ***
```
* - The display text for the timeframe (To do immediately, By 2/1/2017)

** - A hard date, needed for sorting.

*** - not sure if `late_message` and `late_detail` are still needed. 

##base_reminders 
(the template for generating reminders)
```
  id            SERIAL  PRIMARY KEY                 NOT NULL
  name          TEXT                                NOT NULL
  category      INT     REFERENCES categories (id)
  message       TEXT                                NOT NULL
  detail        TEXT                                NOT NULL
  late_message  TEXT                                NOT NULL  **
  late_detail   TEXT                                NOT NULL  **
```

##categories
```
  id    SERIAL  PRIMARY KEY  NOT NULL
  name  TEXT                 NOT NULL
```

##timeframes
```
  id       SERIAL  PRIMARY KEY  NOT NULL
  name     TEXT                 NOT NULL
  formula  INT                  NOT NULL *
```
* - formula used to generate dates. Typically an integer of days before the due date (90, 60, etc.)


##base_reminders_timeframes 
(pivot to facilitate many-to-many relationship of reminders and timeframes
```
  id                SERIAL  PRIMARY KEY                     NOT NULL
  timeframe_id      INT     REFERENCES timeframes (id)      NOT NULL
  base_reminder_id  INT     REFERENCES base_reminders (id)  NOT NULL
```

##content_items
(table to store misc. content items, FAQ page, privacy policy, etc.)
```
  id       SERIAL  PRIMARY KEY  NOT NULL
  name     TEXT                 NOT NULL
  content  TEXT                 NULL
``