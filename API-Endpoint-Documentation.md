# Documentation of the Stud.IP-JSON:API
Introduction
----------

Welcome to the documentation of the Stud.IP-JSON:API! This API can be used to access a lot of data of a Stud.IP installation. The API is based on the [JSON:API specification](https://web.archive.org/web/20200919174830/http://jsonapi.org/), ...

Authentication
-----------------

Stud.IP JSON:API uses three different methods to authenticate users:

* HTTP Basic access authentication
* Stud.IP session cookies
* OAuth1

For HTTP Basic access authentication you need the access data that is also used for a “normal” login. https://hilfe.studip.de/develop/Entwickler/RESTAPI

Users
------

The users of the Stud.IP installations can be queried with the following routes

Scheme
------

All users are mapped in Stud.IP with this schema. The `id` corresponds to the `user_id` used in Stud.IP. The type is `users`.

### Attributes


|Attribute |Description |
|--------------|------------------------------------|
|username |the user name |
|formatted-name|the formatted real name of the user|
|family-name |the last name of the user |
|given-name |the first name of the user |
|name-prefix |possibly prefixed titles |
|name-suffix |possible trailing titles |
|permission |the global authorization level |
|email |the user's e-mail address |
|phone |the user's telephone number |
|homepage |the URL of the user's homepage |
|address |the user's private address |


The authorization level can be one of the following: root, admin, lecturer, tutor, author

The visibility of the attributes “phone”, “homepage”, “address” follows the visibility settings made by the user.

### Relations


|Relation |Description |
|---------------------|------------------------------------------------|
|activitystream |a link to the user's activity stream |
|blubber-postings |the user's blubber |
|contacts |the user's contacts |
|courses |the user's courses (as lecturer) |
|course-memberships |the user's events (as a participant)|
|events |the user's calendar of events |
|institute-memberships|the user's institutes |
|schedule |the user's timetable |


All users
-----------

```
curl --request GET \
    --url https://example.com/users \
    --header “Authorization: Basic `echo -ne ‘root@studip:testing’ | base64`” \

```


> The request returns JSON similar to this:

```
{
  “meta”: {
    “page”: {
      “offset”: 0,
      “limit”: 30,
      “total”: 5
    }
  },
  “links”: {
    “first”: “/?page[offset]=0&page[limit]=30”,
    “last”: “/?page[offset]=0&page[limit]=30”
  },
  “data”: [
    {
      “type”: “users”,
      “id”: “76ed43ef286fb55cf9e41beadb484a9f”,
      “attributes”: {
        “username”: “root@studip”,
        “formatted-name”: “Root Studip”,
        “family-name”: “Studip”,
        “given-name”: “Root”,
        “name-prefix”: “”,
        “name-suffix”: “”,
        “permission”: “root”,
        “email”: “root@localhost”,
        “phone”: null,
        “homepage”: null,
        “address”: null
      },
      “relationships”: {
        “activitystream”: {
          “links”: {
            “related”: “jsonapi.php/v1/users/76ed43ef286fb55cf9e41beadb484a9f/activitystream”
          }
        },
        “blubber-postings”: {
          “links”: {
            “related”: “jsonapi.php/v1/blubber-postings?filter[user]=76ed43ef286fb55cf9e41beadb484a9f”
          }
        },
        “contacts”: {
          “links”: {
            “related”: “jsonapi.php/v1/users/76ed43ef286fb55cf9e41beadb484a9f/contacts”
          }
        },
        “courses”: {
          “links”: {
            “related”: “jsonapi.php/v1/users/76ed43ef286fb55cf9e41beadb484a9f/courses”
          }
        },
        “course-memberships”: {
          “links”: {
            “related”: “jsonapi.php/v1/users/76ed43ef286fb55cf9e41beadb484a9f/course-memberships”
          }
        },
        “events”: {
          “links”: {
            “related”: “jsonapi.php/v1/users/76ed43ef286fb55cf9e41beadb484a9f/events”
          }
        },
        “institute-memberships”: {
          “links”: {
            “related”: “jsonapi.php/v1/users/76ed43ef286fb55cf9e41beadb484a9f/institute-memberships”
          }
        },
        “schedule”: {
          “links”: {
            “related”: “jsonapi.php/v1/users/76ed43ef286fb55cf9e41beadb484a9f/schedule”
          }
        }
      },
      “links”: {
        “self”: “jsonapi.php/v1/users/76ed43ef286fb55cf9e41beadb484a9f”
      },
      “meta”: [


]
    },
    “[...]”
  ]
}

```


This endpoint returns all users in Stud.IP that the JSON:API user with his `credentials` is also allowed to see in Stud.IP itself. The output is paginated and can be expanded by specifying offset and limit.

### HTTP request

GET /users

### Query parameters


|Parameter |Default|Description|
|------------|-------|------------|
|page[offset]|0 |the offset |
|page[limit] |30 |the limit |


### Authorization

This route can only be used by users with the “root” authorization level.

Read out yourself
--------------------

```
curl --request GET \
    --url https://example.com/users/me \
    --header “Authorization: Basic `echo -ne ‘test_dozent:testing’ | base64`”

```


> The request returns JSON similar to this:

```
{
  “data”: {
    “type”: “users”,
    “id”: “205f3efb7997a0fc9755da2b535038da”,
    “attributes”: {
      “username”: “test_dozent”,
      “formatted-name”: “Testaccount lecturer”,
      “family-name”: “Lecturer”,
      “given-name”: “Testaccount”,
      “name-prefix”: “”,
      “name-suffix”: “”,
      “permission”: “lecturer”,
      “email”: “dozent@studip.de”,
      “phone”: null,
      “homepage”: null,
      “address”: null
    },
    “relationships”: {
      “activitystream”: {
        “links”: {
          “related”: “jsonapi.php/v1/users/205f3efb7997a0fc9755da2b535038da/activitystream”
        }
      },
      “blubber-postings”: {
        “links”: {
          “related”: “jsonapi.php/v1/blubber-postings?filter[user]=205f3efb7997a0fc9755da2b535038da”
        }
      },
      “contacts”: {
        “links”: {
          “related”: “jsonapi.php/v1/users/205f3efb7997a0fc9755da2b535038da/contacts”
        }
      },
      “courses”: {
        “links”: {
          “related”: “jsonapi.php/v1/users/205f3efb7997a0fc9755da2b535038da/courses”
        }
      },
      “course-memberships”: {
        “links”: {
          “related”: “jsonapi.php/v1/users/205f3efb7997a0fc9755da2b535038da/course-memberships”
        }
      },
      “events”: {
        “links”: {
          “related”: “jsonapi.php/v1/users/205f3efb7997a0fc9755da2b535038da/events”
        }
      },
      “institute-memberships”: {
        “links”: {
          “related”: “jsonapi.php/v1/users/205f3efb7997a0fc9755da2b535038da/institute-memberships”
        }
      },
      “schedule”: {
        “links”: {
          “related”: “jsonapi.php/v1/users/205f3efb7997a0fc9755da2b535038da/schedule”
        }
      }
    },
    “links”: {
      “self”: “jsonapi.php/v1/users/205f3efb7997a0fc9755da2b535038da”
    },
    “meta”: [

    ]
  }
}

```


With this endpoint you get the Stud.IP user who has authorized access to this endpoint - i.e. yourself.

### HTTP Request

`GET /users/me`

### Query parameters

No query parameters are supported.

### Authorization

This route can be used by any authorized user.

Read out a user
---------------------

```
curl --request GET \
    --url https://example.com/users/<ID> \
    --header “Authorization: Basic `echo -ne ‘test_dozent:testing’ | base64`”

```


This route returns any user. However, invisible users can only see themselves.

### HTTP request

`GET /users/{id}`

### Query parameters

No query parameters are supported.

### Authorization

You can see yourself. “root” may see any user. Locked and invisible users are otherwise not visible.

Delete a user
---------------------

```
curl --request DELETE \
    --url https://example.com/users/<ID> \
    --header “Authorization: Basic `echo -ne ‘test_dozent:testing’ | base64`”

```


This route deletes any user.

### HTTP Request

`DELETE /users/{id}`

### Query parameters

No query parameters are supported.

### Authorization

This route is only activated if the Stud.IP configuration “JSONAPI\_DANGEROUS\_ROUTES\_ALLOWED” is set.

If this is the case, users with the “root” permission level can delete other users. You **cannot** delete yourself.

GET /users/{id}/institute-memberships
-------------------------------------

```
curl --request GET \
    --url https://example.com/users/<ID>/institute-memberships \
    --header “Authorization: Basic `echo -ne ‘test_dozent:testing’ | base64`”

```


With this route you get the memberships in institutions of a user.

### HTTP Request

`GET http://example.com/api/users/{id}/institute-memberships`

### Query parameters

No query parameters are supported.

### Authorization

A user can only view their own memberships in institutions.

Activity streams
----------------

Stud.IP version 3.5 introduces a new API for creating, displaying and filtering context-relevant activities. This API can be used, among other things, to give users a quick overview of the information/activities relevant to them.

Schema “activities”
-------------------

Activity streams contain objects of the type “activities”. These contain a textual description of the activity, a date, a (slightly) more detailed description and the type of activity (the verb). Activities refer to an actor (usually a user), a context in which they take place and an object to which they refer.

### Attributes


|Attribute |Description |
|-------------|-----------------------------------------------------------------|
|title |brief description of the activity: “Who is doing what with whom/what where?”|
|mkdate |date of the activity |
|content | somewhat more detailed description of the activity |
|verb |Type of activity |
|activity-type|type of activity |


The verbs used are standardized. The range of values includes:

`answered, attempted, attended, completed, created, deleted, edited, experienced, failed, imported, interacted, passed, shared, sent, voided`

### Relations

The relations cannot be changed and can only be read out.



* Relation: actor
  * Description: If the actor of the activity is a user, this relation is used to refer to them.
* Relation: context
  * Description: the context in which the activity takes place; can be one of the following: event, institution, user or system.
* Relation: object
  * Description: the object with which the activity takes place; if possible, a route in the JSON:API is referenced here


Read all activities
--------------------------

```
curl --request GET \
    --url https://example.com/users/<USER-ID>/activitystream \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


```
fetch('https://example.com/users/<USER-ID>/activitystream', {
    method: 'GET',
    mode: 'cors',
    headers: new Headers({
        'Authorization': `Basic ${btoa('test_author:testing')}`
    })
}).then(response => console.log(response))

```


> The request returns JSON similar to this:

This route can be used to read the activities that are visible to a user. The activity stream is output paginated. By default, only activities **from the last 6 months** are displayed. This restriction can be changed using the URL parameter 'filter'.

### HTTP request

`GET /users/{id}/activitystream`

### URL parameter



* Parameter: filter
  * Description: Filter option for the activities to be displayed (time and type)
* Parameter: include
  * Description: allows the actor, context and object to be included in the JSON:API response
* Parameter: page
  * Description: Setting options for pagination


#### URL parameter 'filter'

```
curl --request GET \
     --url 'https://example.com/users/<USER-ID>/activitystream?filter\[start\]=1263078000&filter\[end\]=1409695200&filter[activity-type]=documents' \
     --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


This URL parameter can be used to filter by activity type and date. The following filters are possible:


|Filter |Description |
|---------------------|-----------------------------------------------------------------|
|filter[start] |Time restriction: Start of the query interval |
|filter[end] |Time restriction: End of the query interval |
|filter[activity-type]|only activities of this type/these types are returned|


The query interval can be changed using the 'start' and 'end' parameters. By default, all activities from the last 6 months up to the current time are returned. With 'start' and 'end', these interval limits can be set as desired. For these two parameters, only integer values can be specified that indicate the number of seconds since 01.01.1970 up to the desired point in time ('unix epoch time').

The 'activity-type' parameter restricts the activities by type. Possible values are:

`activity, blubber, documents, forum, literature, message, news, participants, schedule, wiki`

To filter for multiple activity types, several of these types can be used, separated by commas.

#### URL parameter 'include'

```
curl --request GET \
     --url 'https://example.com/users/<USER-ID>/activitystream?include=actor,context'\
     --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```



|values |description |
|-------|----------------------------------------------------|
|actor |includes the actors of the supplied activities |
|context|includes the contexts of the delivered activities|
|object |includes the objects of the supplied activities |


The 'include' parameter is used in accordance with the JSON:API specification. Multiple values can also be specified separated by commas.

### Meta information

To make it clear which filters applied to the query, this information is returned as a top-level 'meta' object.

With this route, only the user themselves or root users can see the activities that would be visible to a user.

Announcements (News)
---------------------

Schema “news”
-------------

Announcements consist of their content and some metadata. The duration of the visibility of an announcement is determined by its publication-start and end attributes (see relations).

### Attributes


|Attribute |Description |
|-----------------|------------------------------------------------------|
|title |name of a news |
|content |content of a news item |
|mkdate |creation date of a news item |
|chdate |date of last change |
|publication-start|Start of visibility for the user group of a news item
|publication-end |End of visibility for the user group of a news item |
|comments-allowed |Determine whether comments are allowed (Boolean) |


An example of how to create a news item using the schema follows in Create news.

### Relations


|Relation|Description |
|--------|------------------------------------------|
|author |creator of a news item |
|ranges |global, institute, semester, course, users|


The range of a news item indicates where it is published and thus for whom it is visible.

Comments are attached to an announcement in Stud.IP if the creator of the news has given permission.

### Attributes


|Attribute|Description
|--------|---------------------------|
|content |content of a comment |
|mkdate |Creation date |
|chdate |date of last change|


### Relations


|Relation|Description |
|--------|----------------------------|
|author |The creator of the comment|
|news |The commented news item |


Create news
------------

It is possible to create a news item in various contexts. It can be created globally as system-wide news, course-internal or user-related.

Create a global news item
-------------------------

### Route

`POST /news`

### Authorization

The creation of a global news item currently requires root rights. It is being discussed whether admin rights are sufficient here.

```
   curl --request POST \
       --url https://example.com/news \
       --header “Content-Type: application/vnd.api+json” \
       --header “Authorization: Basic `echo -ne ‘root@studip:testing’ | base64`” \
       --data
       '{“data”: {“type”: “news”, “attributes”: {“title”: “New news”, “comments-allowed”: true, “publication-start”: “2020-01-01T12:12:12+00:00”, “publication-end”: “2021-01-01T12:12:12+00:00”, “content”: “A new news item sees the light of day.”}}}'

```


Create a course news
----------------------

`POST /courses/{id}/news`

```
   curl --request POST \
       --url https://example.com/courses/<COURSE-ID>/news \
       --header “Content-Type: application/vnd.api+json” \
       --header “Authorization: Basic `echo -ne ‘test_dozent:testing’ | base64`” \
       --data
       '{“data”: {“type”: “news”, “attributes”: {“title”: “New news”, “comments-allowed”: true, “publication-start”: “2020-01-01T12:12:12+00:00”, “publication-end”: “2021-01-01T12:12:12+00:00”, “content”: “A new news item sees the light of day.”}}}'

```



|Parameter|Description |
|---------|-----------------|
|id |The ID of the course|


### Authorization

The user must have at least instructor or admin rights within the course.

Create a user news
------------------------

`POST /users/{id}/news`

```
   curl --request POST \
       --url https://example.com/users/<USER-ID>/news \
       --header “Content-Type: application/vnd.api+json” \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \
       --data
       '{“data”: {“type”: “news”, “attributes”: {“title”: “New news”, “comments-allowed”: true, “publication-start”: “2020-01-01T12:12:12+00:00”, “publication-end”: “2021-01-01T12:12:12+00:00”, “content”: “A new news item sees the light of day.”}}}'

```



|Parameter|Description |
|---------|----------------|
|id |The ID of the user|


### Authorization

The user must have at least user rights.

Create a comment
-----------------------

`POST /news/{id}/comments`

```
   curl --request POST \
       --url https://example.com/news/<NEWS-ID>/comments \
       --header “Content-Type: application/vnd.api+json” \
       --header “Authorization: Basic `echo -ne ‘test_dozent:testing’ | base64`” \
       --data
       '{“data”: {“type”: “comments”, “attributes”: {“content”: “A comment has been updated”}}}'

```


\### Authorization The user must have at least user rights.


|parameter|description |
|---------|---------------|
|id |The ID of the news|


Change a news item
-----------------

`PATCH /news/{id}`


|Parameter|Description |
|---------|---------------|
|id |The ID of the news|


The data fields when updating a news item are optional.

```
  curl --request PATCH \
      --url https://example.com/news/<NEWS-ID> \
      --header “Content-Type: application/vnd.api+json” \
      --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \
      --data
      '{“data”: {“type”: “news”, “attributes”: {“title”: “Changes”, “comments-allowed”: true, “publication-start”: “2020-01-01T12:12:12+00:00”, “publication-end”: “2021-01-01T12:12:12+00:00”, “content”: “A news item has been changed.”}}}'

```


### Authorization

The user must be the owner of the news item or have the corresponding root rights.

View a news item
-----------------

`GET /news/{id}`


|parameter|description |
|---------|---------------|
|id |The ID of the news|


```
  curl --request GET \
      --url https://example.com/news/<NEWS-ID> \
      --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \

```


### Authorization

The user must be the owner of the news or have the corresponding range rights.

> The request returns JSON similar to this:

```
{
  “data”: {
    “type”: “news”,
    “id”: “6a8be7e4859e9c781ecc47a2c3498435”,
    “attributes”: {
      “title”: “A testing title”,
      “content”: “Lorem ipsum dolor sit amet, consectetur adipisicing elit”,
      “mkdate”: “2019-04-23T12:10:26+02:00”,
      “chdate”: “2019-04-23T12:10:26+02:00”,
      “publication-start”: “2019-04-23T12:10:26+02:00”,
      “publication-end”: “2019-05-07T12:10:26+02:00”,
      “comments-allowed”: true
    },
    “relationships”: {
      “author”: {
        “data”: {
          “type”: “users”,
          “id”: “e7a0a84b161f3e8c09b4a0a2e8a58147”
        },
        “links”: {
          “related”: “jsonapi.php/v1/users/e7a0a84b161f3e8c09b4a0a2e8a58147”
        }
      },
      “ranges”: {
        “data”: [


],
        “links”: {
          “self”: “jsonapi.php/v1/news/6a8be7e4859e9c781ecc47a2c3498435/relationships/ranges”
        }
      }
    },
    “links”: {
      “self”: “jsonapi.php/v1/news/6a8be7e4859e9c781ecc47a2c3498435”
    }
  }
}

```


All course news
--------------

`GET /courses/{id}/news`


|parameter|description |
|---------|-----------------|
|id |The ID of the course|


```
  curl --request GET \
      --url https://example.com/course/<COURSE-ID>/news \
      --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \

```


### Authorization

The user must be at least a participant of the course.

> The request returns JSON similar to this:

```
{
  “data”: {
    “type”: “news”,
    “id”: “6a8be7e4859e9c781ecc47a2c3498435”,
    “attributes”: {
      “title”: “A testing title”,
      “content”: “Lorem ipsum dolor sit amet, consectetur adipisicing elit”,
      “mkdate”: “2019-04-23T12:10:26+02:00”,
      “chdate”: “2019-04-23T12:10:26+02:00”,
      “publication-start”: “2019-04-23T12:10:26+02:00”,
      “publication-end”: “2019-05-07T12:10:26+02:00”,
      “comments-allowed”: true
    },
    “relationships”: {
      “author”: {
        “data”: {
          “type”: “users”,
          “id”: “e7a0a84b161f3e8c09b4a0a2e8a58147”
        },
        “links”: {
          “related”: “jsonapi.php/v1/users/e7a0a84b161f3e8c09b4a0a2e8a58147”
        }
      },
      “ranges”: {
        “data”: [


],
        “links”: {
          “self”: “jsonapi.php/v1/news/6a8be7e4859e9c781ecc47a2c3498435/relationships/ranges”
        }
      }
    },
    “links”: {
      “self”: “jsonapi.php/v1/news/6a8be7e4859e9c781ecc47a2c3498435”
    }
  }
}

```


All user news
----------------

`GET /users/{id}/news`


|parameter|description |
|---------|------------------|
|id |The ID of the user|


```
   curl --request GET \
       --url https://example.com/user/<USER-ID>/news \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \

```


### Authorization

The user must at least be logged in or have root privileges.

> The request returns JSON similar to this:

```
{
  “data”: {
    “type”: “news”,
    “id”: “0e8df7da383d7515c4dc081bfe889897”,
    “attributes”: {
    “title”: “New news”,
    “content”: “A new news item sees the light of day.”,
    “mkdate”: “2018-06-19T16:08:51+02:00”,
    “chdate”: “2018-08-15T14:22:38+02:00”,
    “publication-start”: “2018-06-19T16:08:51+02:00”,
    “publication-end”: “2066-12-05T15:08:51+01:00”,
    “comments-allowed”: true
    },
    “relationships”: {
      “author”: {
        “data”: {
          “type”: “users”,
          “id”: “76ed43ef286fb55cf9e41beadb484a9f”
        },
        “links”: {
          “related”: “/stud35/plugins.php/argonautsplugin/users/76ed43ef286fb55cf9e41beadb484a9f”
        }
      },
      “ranges”: {
        “data”: [
        {
          “type”: “users”,
          “id”: “1b7d3834e42c1569947e0eab7b63ed19”
        }
        ],
          “links”: {
          “self”: “/stud35/plugins.php/argonautsplugin/news/0e8df7da383d7515c4dc081bfe889897/relationships/ranges”
          }
      }
    },
    “links”: {
      “self”: “/stud35/plugins.php/argonautsplugin/news/0e8df7da383d7515c4dc081bfe889897”
    }
  }
}

```


All news comments
--------------------

GET /news/{id}/comments


|parameter|description |
|---------|-----------------|
|id |The ID of a news item|


All global news
------------------

`GET /studip/news`

```
   curl --request GET \
       --url https://example.com/user/studip/news \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \

```


### Authorization

The user must at least be logged in or have root privileges.

> The request returns JSON similar to this:

```
{
  “data”: {
    “type”: “news”,
    “id”: “0e8df7da383d7515c4dc081bfe889897”,
    “attributes”: {
    “title”: “Global News”,
    “content”: “A new news item sees the light of day.”,
    “mkdate”: “2018-06-19T16:08:51+02:00”,
    “chdate”: “2018-08-15T14:22:38+02:00”,
    “publication-start”: “2018-06-19T16:08:51+02:00”,
    “publication-end”: “2066-12-05T15:08:51+01:00”,
    “comments-allowed”: true
    },
    “relationships”: {
      “author”: {
        “data”: {
          “type”: “users”,
          “id”: “76ed43ef286fb55cf9e41beadb484a9f”
        },
        “links”: {
          “related”: “/stud35/plugins.php/argonautsplugin/users/76ed43ef286fb55cf9e41beadb484a9f”
        }
      },
      “ranges”: {
        “data”: [
        {
          “type”: “global”,
          “id”: “studip”
        }
        ],
          “links”: {
          “self”: “/stud35/plugins.php/argonautsplugin/news/0e8df7da383d7515c4dc081bfe889897/relationships/ranges”
          }
      }
    },
    “links”: {
      “self”: “/stud35/plugins.php/argonautsplugin/news/0e8df7da383d7515c4dc081bfe889897”
    }
  }
}

```


Retrieve all news of the currently logged in user
--------------------------------------------------

`GET /news`

```
  curl --request GET \
      --url https://example.com/news \
      --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \

```


### Authorization

The user must at least be logged in or have root privileges.

> The request returns JSON similar to this:

```
{
  “data”: {
    “type”: “news”,
    “id”: “0e8df7da383d7515c4dc081bfe889897”,
    “attributes”: {
    “title”: “New news”,
    “content”: “A new news item sees the light of day.”,
    “mkdate”: “2018-06-19T16:08:51+02:00”,
    “chdate”: “2018-08-15T14:22:38+02:00”,
    “publication-start”: “2018-06-19T16:08:51+02:00”,
    “publication-end”: “2066-12-05T15:08:51+01:00”,
    “comments-allowed”: true
    },
    “relationships”: {
      “author”: {
        “data”: {
          “type”: “users”,
          “id”: “76ed43ef286fb55cf9e41beadb484a9f”
        },
        “links”: {
          “related”: “/stud35/plugins.php/argonautsplugin/users/76ed43ef286fb55cf9e41beadb484a9f”
        }
      },
      “ranges”: {
        “data”: [
        {
          “type”: “users”,
          “id”: “1b7d3834e42c1569947e0eab7b63ed19”
        }
        ],
          “links”: {
          “self”: “/stud35/plugins.php/argonautsplugin/news/0e8df7da383d7515c4dc081bfe889897/relationships/ranges”
          }
      }
    },
    “links”: {
      “self”: “/stud35/plugins.php/argonautsplugin/news/0e8df7da383d7515c4dc081bfe889897”
    }
  }
}

```


Delete a news item
------------------

`DELETE /news/{id}`


|parameter|description |
|---------|---------------|
|id |The ID of the news|


### Authorization

This route can only be used by the user of the news in question.

```
   curl --request DELETE \
       --url https://example.com/news/<NEWS-ID> \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \

```


\### Authorization

The user must at least be logged in or have root rights.

Delete a comment
------------------------

`DELETE /comments/{id}`


|Parameter|Description |
|---------|-----------------------|
|id |The ID of a comment|


```
   curl --request DELETE \
       --url https://example.com/comments/studip/news \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \

```


All news ranges
----------------

`GET /news/{id}/relationships/ranges`

see http://jsonapi.org/format/#fetching-relationships

Set News-Ranges
------------------

`PATCH /news/{id}/relationships/ranges`

see http://jsonapi.org/format/#crud-updating-to-many-relationships

Add News-Ranges
-----------------------

`POST /news/{id}/relationships/ranges`

see http://jsonapi.org/format/#crud-updating-to-many-relationships

Delete News-Ranges
--------------------

`DELETE /news/{id}/relationships/ranges`

see http://jsonapi.org/format/#crud-updating-to-many-relationships

Blubber
-------

Schema 'blubber-postings'
-------------------------

The content is saved as plain text and html. Meta data provides information about the time and topic of a message.

### Attributes



* Attribute: context-type
  * Description: the type of context; event (“course”), public (“global”) or user (“user”)
* Attribute: content
  * Description: the text of the Blubber contribution; may contain Stud.IP markup
* Attribute: content-html
  * Description: the text of the Blubber contribution; formatted as HTML
* Attribute: mkdate
  * Description: creation date
* Attribute: chdate
  * Description: Date of the last change
* Attribute: discussion-time
  * Description: Date of the last activity
* Attribute: tags
  * Description: a list of tags


### Relations


|Relation |Description |
|---------|------------------------------------------------------|
|author |author of the message |
|comments |subordinate blubber |
|context |Who the blubber is displayed to: users, courses, public|
|mentions |Topic of a blubber entry |
|parent |assigned blubber entry |
|resharers| |


All entries
--------------

```
curl --request GET \
    --url https://example.com/blubber-postings \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


```
fetch('https://example.com/blubber-postings', {
    method: 'GET',
    mode: 'cors',
    headers: new Headers({
        'Authorization': `Basic ${btoa('test_author:testing')}`
    })
}).then(response => console.log(response))

```


All Blubber posts that could be seen in Stud.IP are displayed.

### HTTP request

`GET /blubber-postings`

### URL parameters


|Parameter|Description |
|---------|--------------------------------------------------------------------------------|
|filter |Filter option of the blubber postings to be displayed |
|include |dependent resources that are also returned (JSON:API specification)|
|page |Setting options for pagination |


#### URL parameter 'filter'

This URL parameter can be used to filter according to the type and date of the activities. The following filters are possible:

Beispiel-Url: “https://example.com/blubber-postings?filter\[user\]=205f3efb7997a0fc9755da2b535038da”


|Filter |Description |
|--------------|-------------------------------------------------|
|filter[course]|Filters bubble entries for an event||
|filter[user] |Filters bubble entries for a user |


#### URL parameter 'include'

Adds the following attributes to the output.


|value |description |
|---------|----------------------------------------------------|
|author |The author of a blubber |
|comments |Attached blubber |
|context |Who the post is displayed to (users, courses, public)|
|mentions | |
|resharers| |


Read post
----------------

Read a specific Blubber entry.

### HTTP Request

`GET /blubber-postings/{id}`

### Parameter


|parameter|description |
|---------|--------------------|
|id |ID of the blubber-post|


### Authorization

This route can be used by all users.

```
   curl --request GET \
       --url https://example.com/blubber-postings/<posting-id> \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


Create post
---------------

```
   curl --request POST \
       --url https://example.com/blubber-postings \
       --header “Content-Type: application/vnd.api+json” \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \
       --data \
       '{“data”:{“type”: “blubber-postings”, “attributes”:{“context-type”: “course”, “content”: “A new blubber post”}, “relationships”:{“context”:{“data”:{“type”: “courses”, “id”:“<CID>”}}}}}'

```


This route can be used to create a bubble post. This can be a public or private post, but blubbers in events can also be created via this route.

### HTTP Request

`POST /blubber-postings`

### HTTP request body

In the request body, the new post must be a `resource object` of the type “blubber-postings”.

The attributes “content” and “context-type” are required.

Depending on the value of the “context-type” attribute, a “context” relation must also be specified.

If this attribute has the value “course”, a course must be specified as the “context” relation as `resource identified`.

### Parameters

No parameters are required for this request.

### Authorization

This route can be used by all users.

Edit post
-----------------

Updates a Blubber post.

### HTTP Request

`PATCH /blubber-postings/{id}`

### Parameter


|parameter|description |
|---------|--------------------|
|id |ID of the blubber-post|


### Authorization

The sender of the request must be the owner of the Blubber post or root.

```
   curl --request PATCH \
       --url https://example.com/blubber-postings/<blubber-id> \
       --header “Content-Type: application/vnd.api+json” \
       --header “Authorization: Basic `echo -ne ‘root@studip:testing’ | base64`” \
       --data
       '{“data”:{“type”: “blubber-postings”, “attributes”:{“context-type”: “course”, “content”: “A modified blubber post”}, “relationships”:{“context”:{“data”:{“type”: “courses”, “id”: “a07535cf2f8a72df33c12ddfa4b53dde”}}}}}'

```


Delete post
----------------

Deletes a blubber entry.

### HTTP Request

`DELETE /blubber-postings/{id}`

### Parameter


|parameter|description |
|---------|--------------------|
|id |ID of the blubber-post|


### Authorization

The sender of the request must be the owner of the Blubber post or root.

```
   curl --request DELETE \
       --url https://example.com/blubber-postings/<blubber-id> \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \

```


Relation 'author'
-----------------

Returns the author of a Blubber post.

### HTTP Request

`GET /blubber-postings/{id}/relationships/author`

### Parameter


|parameter|description |
|---------|--------------------|
|id |ID of the blubber-post|


### Authorization

This route can be used by all users.

```
   curl --request GET \
       --url https://example.com/blubber-postings/<posting-id>/relationships/author \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


Comments of a Blubber post
---------------------------------

Returns all comments of a Blubber post.

### HTTP Request

`GET /blubber-postings/{id}/comments`

### Parameter


|parameter|description |
|---------|--------------------|
|id |ID of the blubber-post|


### Authorization

This route can be used by all users.

```
   curl --request GET \
       --url https://example.com/blubber-postings/<posting-id>/comments \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


Comment post
--------------------

Creates a comment on a Blubber post.

### HTTP Request

`POST /blubber-postings/{id}/comments`

### Parameter


|parameter|description |
|---------|--------------------|
|id |ID of the blubber-post|


### Authorization

This route can be used by all users.

```
   curl --request POST \
       --url https://example.com/blubber-postings/<posting-id>/comments \
       --header “Content-Type: application/vnd.api+json” \
       --header “Authorization: Basic `echo -ne ‘root@studip:testing’ | base64`” \
       --data
       '{“data”: {“type”: “blubber-postings”, “attributes”: {“content”: “A new blubber comment”}}}'

```


### HTTP request

`GET /blubber-postings/{id}/relationships/comments`

### Parameter


|parameter|description |
|---------|--------------------|
|id |ID of the blubber-post|


### Authorization

This route can be used by all users.

```
   curl --request GET \
       --url https://example.com/blubber-postings/<posting-id>/relationships/comments \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


Relation 'context'
------------------

Returns the scope (visibility) of a Blubber post.

### HTTP Request

`GET /blubber-postings/{id}/relationships/context`

### Parameter


|parameter|description |
|---------|--------------------|
|id |ID of the blubber-post|


### Authorization

This route can be used by all users.

```
   curl --request GET \
       --url https://example.com/blubber-postings/<posting-id>/relationships/context \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


Mentions of a contribution
---------------------------

Indicates whether and in which posts there is a reference to this post.

### HTTP request

`GET /blubber-postings/{id}/mentions`

### Parameter


|parameter|description |
|---------|--------------------|
|id |ID of the blubber-post|


### Authorization

This route can be used by all users.

```
   curl --request GET \
       --url https://example.com/blubber-postings/<posting-id>/mentions \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


Relation 'mentions'
-------------------

Returns the reference of the posts in which this post is mentioned.

### HTTP Request

`GET /blubber-postings/{id}/relationships/mentions`

### Parameter


|parameter|description |
|---------|--------------------|
|id |ID of the blubber-post|


### Authorization

This route can be used by all users.

```
   curl --request GET \
       --url https://example.com/blubber-postings/<posting-id>/relationships/mentions \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


Returns the reference of users who shared this post.

### HTTP Request

`GET /blubber-postings/{id}/relationships/resharers`

### Parameter


|parameter|description |
|---------|--------------------|
|id |ID of the blubber-post|


### Authorization

This route can be used by all users.

```
   curl --request GET \
       --url https://example.com/blubber-postings/<posting-id>/relationships/resharers \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


Read blubber stream
-----------------------

Returns a sequence of blubber entries.

`GET /blubber-streams/{id}`

### Parameter


|parameter|description |
|---------|----------------------|
|id |ID of the blubber stream|


### Authorization

This route can be used by all users.

```
   curl --request GET \
       --url https://example.com/blubber-postings/<posting-id>/blubber-streams/<stream-id> \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


File section v3.5
-----------------

In Stud.IP, each institution and each course has its own file area. File areas are (special) folders. Folders can contain files and folders, which in turn can contain files and folders.

There are different types of folders, which generally differ in terms of who can see them and who has read and/or write access to these folders.

Three types of entities are used in the file area of Stud.IP v3.5. There are documents (type=documents), folders (type=document-folders) and licenses (type=document-licenses).

Schema “documents”
------------------

In Stud.IP you can integrate documents in two ways. On the one hand, documents can be uploaded. On the other hand, a URL can also simply be stored, which is issued to users via the Stud.IP proxy. Documents consist of their metadata (such as name and description) as well as their actual content.

TODO: download-link, url

### Relationships

Currently, the relations can only be read but not changed.



* Relation: license
  * Description: the license of the document
* Relation: owner
  * Description: the owner of the document
* Relation: parent
  * Description: location of the document; either a folder or a message
* Relation: range
  * Description: link to the file range where the document is located; either an event or an institution


### Attributes


|Attribute |Description |
|-----------|-----------------------------------------------|
|name |name of the document |
|description|Description of the document |
|filename |file name of the document |
|mkdate |creation date |
|chdate |Date of last change |
|filesize |size of the file in bytes |
|downloads |Number of previous downloads |
|priority |order number; used for sorting in Stud.IP|


### Meta information

A document returns the URL for retrieving and updating its content as meta information.

Schema “document-folders”
-------------------------

Folders contain documents and can be restricted in access

### Attributes


|Attribute |Description |
|-----------|-----------------------------------------------------------------------------|
|name |name of the folder |
|description|Description of the folder |
|permission |Access restriction of the folder; a string consisting of at most “frwx”|
|mkdate |creation date |
|chdate |date of the last change |
|priority |order number; used for sorting in Stud.IP |


The access restriction is coded as a string, similar to the file system of an operating system. At most, it consists of the letters “frwx”. The letters mean the following:


|letter|meaning |
|---------|-------------------------------------------------------|
|f |Create folder (All users can create folders)|
|r |Read (files can be downloaded) |
|w |Write (files can be uploaded) |
|x |Visibility (folder is displayed) |


### Relationships

Currently, the relations can only be read but not changed.



* Relation: documents
  * Description: the documents in the folder
* Relation: document-folders
  * Description: the folders in the folder
* Relation: owner
  * Description: the owner of the folder
* Relation: parent
  * Description: the parent folder of the folder, if there is one
* Relation: range
  * Description: link to the file range in which the document is located; either an event or an institution


Schema “document-licenses”
--------------------------

Licenses can be assigned to documents.


|Attribute |Description |
|-------------------|-----------------------|
|name |name of the license |
|description |description of the license|
|student-description|TODO |
|protected |TODO |


Licenses have no relations.

All documents of an event/institution
----------------------------------------------

```
curl --request GET \
    --url https://example.com/courses/<COURSE-ID>/documents \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


```
fetch('https://example.com/courses/<COURSE-ID>/documents', {
    method: 'GET',
    mode: 'cors',
    headers: new Headers({
        'Authorization': `Basic ${btoa('test_author:testing')}`
    })
}).then(response => console.log(response))

```


> The request returns JSON similar to this:

```
{
  “meta”: {
    “page”: {
      “offset”: 0,
      “limit”: 30,
      “total”: 1
    }
  },
  “links”: {
    “first”: “/?page[offset]=0&page[limit]=30”,
    “last”: “/?page[offset]=0&page[limit]=30”
  },
  “data”: [
    {
      “type”: “documents”,
      “id”: “210ea083325e12fdb2dd6eaa534d0570”,
      “attributes”: {
        “name”: “test.json”,
        “description”: “A description”,
        “filename”: “test.json”,
        “mkdate”: “2018-01-24T09:52:13+01:00”,
        “chdate”: “2018-01-24T09:52:13+01:00”,
        “filesize”: 17,
        “downloads”: 0,
        “priority”: 0
      },
      “relationships”: {
        “parent”: {
          “data”: {
            “type”: “document-folders”,
            “id”: “b0243fbbd542ffa5d00eca4791540f03”
          },
          “links”: {
            “related”: “https://example.com/document-folders/b0243fbbd542ffa5d00eca4791540f03”
          }
        },
        “range”: {
          “data”: {
            “type”: “courses”,
            “id”: “a07535cf2f8a72df33c12ddfa4b53dde”
          },
          “links”: {
            “related”: “https://example.com/courses/a07535cf2f8a72df33c12ddfa4b53dde”
          }
        },
        “owner”: {
          “data”: {
            “type”: “users”,
            “id”: “e7a0a84b161f3e8c09b4a0a2e8a58147”
          },
          “links”: {
            “related”: “https://example.com/users/e7a0a84b161f3e8c09b4a0a2e8a58147”
          }
        }
      },
      }, “links”: {
        “self”: “https://example.com/documents/210ea083325e12fdb2dd6eaa534d0570”
      },
      “meta”: {
        “download-url”: “https://example.com/documents/210ea083325e12fdb2dd6eaa534d0570/content”
      }
    }
  ]
}

```


If the file area is activated in an event, you can use this route to query **all** documents of an event.

### HTTP Request

`GET /jsonapi/courses/{id}/documents`

### URL parameters


|parameter|description |
|---------|------------------------|
|id |the ID of the event|


### Authorization

This route can be used by all users who have access to the corresponding event or facility.

All folders of an event/facility
-------------------------------------------

```
curl --request GET \
    --url https://example.com/courses/<COURSE-ID>/document-folders \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


```
fetch('https://example.com/courses/<COURSE-ID>/document-folders', {
    method: 'GET',
    mode: 'cors',
    headers: new Headers({
        'Authorization': `Basic ${btoa('test_author:testing')}`
    })
}).then(response => console.log(response))

```


> The request returns JSON similar to this:

```
{
  “meta”: {
    “page”: {
      “offset”: 0,
      “limit”: 30,
      “total”: 1
    }
  },
  “links”: {
    “first”: “/?page[offset]=0&page[limit]=30”,
    “last”: “/?page[offset]=0&page[limit]=30”
  },
  “data”: [
    {
      “type”: “document-folders”,
      “id”: “4e06de84a2812908879eef42c9d652d9”,
      “attributes”: {
        “name”: “General files”,
        “description”: “General description”,
        “permission”: “frwx”,
        “mkdate”: “2018-01-24T12:08:38+01:00”,
        “chdate”: “2018-01-24T12:08:38+01:00”,
        “priority”: 0
      },
      “relationships”: {
        “documents”: {
          “links”: {
            “related”: “https://example.com/document-folders/4e06de84a2812908879eef42c9d652d9/documents”
          }
        },
        “document-folders”: {
          “links”: {
            “related”: “https://example.com/document-folders/4e06de84a2812908879eef42c9d652d9/document-folders”
          }
        },
        “owner”: {
          “data”: {
            “type”: “users”,
            “id”: “e7a0a84b161f3e8c09b4a0a2e8a58147”
          },
          “links”: {
            “related”: “https://example.com/users/e7a0a84b161f3e8c09b4a0a2e8a58147”
          }
        },
        “range”: {
          “data”: {
            “type”: “courses”,
            “id”: “a07535cf2f8a72df33c12ddfa4b53dde”
          },
          “links”: {
            “related”: “https://example.com/courses/a07535cf2f8a72df33c12ddfa4b53dde”
          }
        }
      },
      }, “links”: {
        “self”: “https://example.com/document-folders/4e06de84a2812908879eef42c9d652d9”
      }
    }
  ]
}

```


If the file area is activated in an event, you can use this route to query **all** folders of an event to which you have access.

### HTTP Request

`GET /(courses|institutes)/{id}/document-folders`

### URL parameter


|parameter|description |
|---------|------------------------|
|id |the ID of the event|


### Authorization

This route can be used by all users who have access to the corresponding event or institution. However, only those folders are shown that the user can use.

Read out a document
---------------------

```
curl --request GET \
    --url https://example.com/documents/{id} \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


```
fetch('https://example.com/documents/{id}', {
    method: 'GET',
    mode: 'cors',
    headers: new Headers({
        'Authorization': `Basic ${btoa('test_author:testing')}`
    })
}).then(response => console.log(response))

```


> The request returns JSON similar to this:

```
{
  “data”: {
    “type”: “documents”,
    “id”: “81a3eec43cf70a11b9926649f19b3988”,
    “attributes”: {
      “name”: “test.json”,
      “description”: “A description”,
      “filename”: “test.json”,
      “mkdate”: “2018-01-24T13:36:18+01:00”,
      “chdate”: “2018-01-24T13:36:18+01:00”,
      “filesize”: 17,
      “downloads”: 0,
      “priority”: 0
    },
    “relationships”: {
      “parent”: {
        “data”: {
          “type”: “document-folders”,
          “id”: “dab61ecc743f55662311bec4afcfc7e9”
        },
        “links”: {
          “related”: “https://example.com/document-folders/dab61ecc743f55662311bec4afcfc7e9”
        }
      },
      “range”: {
        “data”: {
          “type”: “courses”,
          “id”: “a07535cf2f8a72df33c12ddfa4b53dde”
        },
        “links”: {
          “related”: “https://example.com/courses/a07535cf2f8a72df33c12ddfa4b53dde”
        }
      },
      “owner”: {
        “data”: {
          “type”: “users”,
          “id”: “e7a0a84b161f3e8c09b4a0a2e8a58147”
        },
        “links”: {
          “related”: “https://example.com/users/e7a0a84b161f3e8c09b4a0a2e8a58147”
        }
      }
    },
    }, “links”: {
      “self”: “https://example.com/documents/81a3eec43cf70a11b9926649f19b3988”
    },
    “meta”: {
      “download-url”: “https://example.com/documents/81a3eec43cf70a11b9926649f19b3988/content”
    }
  }
}

```


With this route you can read out a single document if you have access to it.

### HTTP Request

`GET https://example.com/documents/{id}`

### URL parameters


|Parameter|Description |
|---------|--------------------|
|id |the ID of the document|


### Authorization

Authors only see limited documents in their courses (according to the usual Stud.IP rules). Tutors and lecturers have access to all documents of their course; administrators accordingly to documents belonging to courses of their institutions; root of course to all.

Download a document file
---------------------------------

```
curl --request GET \
    --url https://example.com/documents/{id} \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


```
fetch('https://example.com/documents/{id}/content', {
    method: 'GET',
    mode: 'cors',
    headers: new Headers({
        'Authorization': `Basic ${btoa('test_author:testing')}`
    })
}).then(response => console.log(response))

```


> The request usually does not return any JSON. (Unless the document was a JSON object).

You can use this route to download the actual file. This is usually not delivered as JSON.

### HTTP request

`GET https://example.com/documents/{id}/content`

### URL parameter


|parameter|description |
|---------|--------------------|
|id |the ID of the document|


### Authorization

Authors can only download documents in their courses to a limited extent (according to the usual Stud.IP rules). Tutors and lecturers have access to all documents of their course; administrators accordingly to documents belonging to courses of their institutions; Root of course to all.

Updating a document file
---------------------------------

```
curl --request POST --form 'file=@die-aktuelle-datei.jpg' \
     --header “Authorization: Basic `echo -ne ‘test_dozent:testing’ | base64`” \
     --url “https://example.com/documents/{id}/content”

```


This route can be used to update the content of an existing document.

To do this, send a `POST`\ request to the same route from which you would download the content.

### HTTP request

`POST https://example.com/documents/{id}/content`

### URL parameter


|parameter|description |
|---------|--------------------|
|id |the ID of the document|


### Authorization

The authorization rules for updating the content of a document are complex. As a rule, you are allowed to update your own documents and tutors and lecturers are allowed to update most other documents. The authorization rules correspond to the behavior that Stud.IP shows via the web interface.

Create a document
----------------------

A document is always created in a folder. Since, as described above, documents consist of metadata **and** content, the creation of a file must be done in two steps. You can either a.) upload the content first and then adjust the metadata (such as description and license) or b.) create the file with the metadata first and then upload the content afterwards.

### Variant a.

```
curl --request POST --form 'file=@eine-neue-datei.jpg' \
     --header “Authorization: Basic `echo -ne ‘test_dozent:testing’ | base64`” \
     --url “https://example.com/document-folders/{id}/documents”

```


First send a `POST`\-request with `Content-Type: multipart/form-data` and the file in the request body to the URL specified below.

If successful, you will receive a status code 201 and a location header that takes you to the newly created document in the JSON:API.

The _filename_ is taken from the upload by default and is also used for the name of the file.

If you want to use a different file name, you can use an HTTP header such as: `Slug: new-filename.txt`.

The JSON:API representation of the uploaded file is obtained via the URL from the `Location`\ header received.

Modifications to the metadata (such as description etc.) can now be made with a (JSON:API-typical) `PATCH`\ request to this route.

### Variant b.

```
curl --request POST \
    --url https://example.com/document-folders/{id}/documents \
    --header “Content-Type: application/vnd.api+json” \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \
    --data '{“data”: { “type”: “documents”, “attributes”: { “name”: “iason.txt”, “description”: “Iason's CV”, “filename”: “iason.txt”}}}'

```


First, send a `POST`\ request with `Content-Type: application/vnd.api+json` to the URL specified below.

The request body must then contain a JSON:API-typical representation of the new document. If successful, you will then receive a representation of the newly created file, which currently has no content.

The content must therefore be uploaded in a second request. To do this, a `POST`\ request is sent to the `content`\ URL as described under “Updating a document file”.

### HTTP request

`POST https://example.com/document-folders/{id}/documents`

### URL parameters


|parameter|description |
|---------|--------------------|
|id |the ID of the document|


### HTTP request body

The request body must contain the new document as a single `resource object`. The `resource object` must contain “documents” in the `type`\ attribute and must not have an `id`.

```
// An example:

POST /document-folders/{id}/documents HTTP/1.1
Content-Type: application/vnd.api+json
Accept: application/vnd.api+json

{
  “data”: {
    “type”: “documents”,
    “attributes”: {
      “name”: “The name of the document”,
      “description”: “The description of the document”,
      “filename”: “test-file.txt”
    }
}

```


### Authorization

The authorizations for creating a document in a folder are complex and correspond to those used in the web interface of Stud.IP.

Delete a document
---------------------

```
curl --request DELETE \
    --url https://example.com/documents/{id} \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


```
fetch('https://example.com/documents/{id}', {
    method: 'DELETE',
    mode: 'cors',
    headers: new Headers({
        'Authorization': `Basic ${btoa('test_author:testing')}`
    })
}).then(response => console.log(response))

```


> The request returns nothing.

This route can be used to delete a file. In accordance with the JSON API specification, the server responds with a status code 204 if successful.

### HTTP request

`DELETE https://example.com/documents/{id}`

### URL parameter


|Parameter|Description |
|---------|--------------------|
|id |the ID of the document|


### Authorization

Own files can be deleted. Otherwise, the restrictions applicable to the course or institution apply exactly as in the usual Stud.IP.

Change a document
--------------------

```
curl --request PATCH \
    --url https://example.com/documents/{id} \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


```
fetch('https://example.com/documents/{id}', {
    method: 'PATCH',
    mode: 'cors',
    headers: new Headers({
        'Authorization': `Basic ${btoa('test_author:testing')}`
    })
}).then(response => console.log(response))

```


The attributes `name` and `description` and the `license`\ relation of a document can be changed using a `PATCH`\ request. The request body contains a suitable `resource object` for this purpose.

### HTTP request

`PATCH https://example.com/documents/{id}`

### URL parameter


|parameter|description |
|---------|--------------------|
|id |the ID of the document|


### HTTP request body

The request body must contain the modified document as a single `resource object`. If attributes or relations are omitted, the server interprets this as if they were included with their current values.

```
// An example:

POST /documents/17 HTTP/1.1
Content-Type: application/vnd.api+json
Accept: application/vnd.api+json

{
  “data”: {
    “type”: “documents”,
    “id”: “17”,
    “attributes”: {
      “name”: “The new name of the document”
      “description”: “The new description of the document”
    }
}

```


### Authorization

When changing the metadata of a document, the restrictions applicable to the course or institution apply exactly as in the usual Stud.IP web interface.

Read out a folder
---------------------

```
curl --request GET \
    --url https://example.com/document-folders/{id} \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


```
fetch('https://example.com/document-folders/{id}', {
    method: 'GET',
    mode: 'cors',
    headers: new Headers({
        'Authorization': `Basic ${btoa('test_author:testing')}`
    })
}).then(response => console.log(response))

```


> The request returns JSON similar to this:

```
{
  “data”: {
    “type”: “document-folders”,
    “id”: “106ca0f8cc1534f79770499fee2f2f91”,
    “attributes”: {
      “name”: “General files”,
      “description”: “General description”,
      “permission”: “frwx”,
      “mkdate”: “2018-01-30T10:07:17+01:00”,
      “chdate”: “2018-01-30T10:07:17+01:00”,
      “priority”: 0
    },
    “relationships”: {
      “documents”: {
        “links”: {
          “related”: “https://example.com/document-folders/106ca0f8cc1534f79770499fee2f2f91/documents”
        }
      },
      “document-folders”: {
        “links”: {
          “related”: “https://example.com/document-folders/106ca0f8cc1534f79770499fee2f2f91/document-folders”
        }
      },
      “owner”: {
        “data”: {
          “type”: “users”,
          “id”: “e7a0a84b161f3e8c09b4a0a2e8a58147”
        },
        “links”: {
          “related”: “https://example.com/users/e7a0a84b161f3e8c09b4a0a2e8a58147”
        }
      },
      “range”: {
        “data”: {
          “type”: “courses”,
          “id”: “a07535cf2f8a72df33c12ddfa4b53dde”
        },
        “links”: {
          “related”: “https://example.com/courses/a07535cf2f8a72df33c12ddfa4b53dde”
        }
      }
    },
    }, “links”: {
      “self”: “https://example.com/document-folders/106ca0f8cc1534f79770499fee2f2f91”
    }
  }
}

```


### HTTP Request

`GET https://example.com/document-folders/{id}`

### URL parameters


|parameter|description |
|---------|------------------|
|id |the ID of the folder|


### Authorization

Authors only see restricted folders in their courses (according to the usual Stud.IP rules). Tutors and lecturers have access to all folders of their course; administrators accordingly to folders belonging to courses of their institutions; Root of course to all folders.

All child folders of a folder
-----------------------------

```
curl --request GET \
    --url https://example.com/document-folders/{id}/document-folders \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


```
fetch('https://example.com/document-folders/{id}/document-folders', {
    method: 'GET',
    mode: 'cors',
    headers: new Headers({
        'Authorization': `Basic ${btoa('test_author:testing')}`
    })
}).then(response => console.log(response))

```


> The request returns JSON similar to this:

```
{
  “meta”: {
    “page”: {
      “offset”: 0,
      “limit”: 30,
      “total”: 2
    }
  },
  “links”: {
    “first”: “/?page[offset]=0&page[limit]=30”,
    “last”: “/?page[offset]=0&page[limit]=30”
  },
  “data”: [
    {
      “type”: “document-folders”,
      “id”: “b819b13a4845547ed77db16f03969900”,
      “attributes”: {
        “name”: “child1”,
        “description”: null,
        “permission”: “frwx”,
        “mkdate”: “2018-01-30T10:30:41+01:00”,
        “chdate”: “2018-01-30T10:30:41+01:00”,
        “priority”: 0
      },
      “relationships”: {
        “documents”: {
          “links”: {
            “related”: “https://example.com/document-folders/b819b13a4845547ed77db16f03969900/documents”
          }
        },
        “document-folders”: {
          “links”: {
            “related”: “https://example.com/document-folders/b819b13a4845547ed77db16f03969900/document-folders”
          }
        },
        “owner”: {
          “data”: {
            “type”: “users”,
            “id”: “e7a0a84b161f3e8c09b4a0a2e8a58147”
          },
          “links”: {
            “related”: “https://example.com/users/e7a0a84b161f3e8c09b4a0a2e8a58147”
          }
        },
        “parent”: {
          “data”: {
            “type”: “document-folders”,
            “id”: “9414828f7dd9c36975ac44e464f68d9c”
          },
          “links”: {
            “related”: “https://example.com/document-folders/9414828f7dd9c36975ac44e464f68d9c”
          }
        },
        “range”: {
          “data”: {
            “type”: “courses”,
            “id”: “a07535cf2f8a72df33c12ddfa4b53dde”
          },
          “links”: {
            “related”: “https://example.com/courses/a07535cf2f8a72df33c12ddfa4b53dde”
          }
        }
      },
      }, “links”: {
        “self”: “https://example.com/document-folders/b819b13a4845547ed77db16f03969900”
      }
    },
    “[...]”
  ]
}

```


### HTTP Request

`GET https://example.com/document-folders/{id}/document-folders`

### URL parameters


|parameter|description |
|---------|------------------|
|id |the ID of the folder|


### Authorization

You can only see the child folders of a folder if you would like to see the folder. In addition, the Stud.IP-usual restrictions apply: Homework orders and file permissions are taken into account accordingly.

All documents in a folder
----------------------------

```
curl --request GET \
    --url https://example.com/document-folders/{id}/documents \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


```
fetch('https://example.com/document-folders/{id}/documents', {
    method: 'GET',
    mode: 'cors',
    headers: new Headers({
        'Authorization': `Basic ${btoa('test_author:testing')}`
    })
}).then(response => console.log(response))

```


> The request returns JSON similar to this:

```
{
  “meta”: {
    “page”: {
      “offset”: 0,
      “limit”: 30,
      “total”: 2
    }
  },
  “links”: {
    “first”: “/?page[offset]=0&page[limit]=30”,
    “last”: “/?page[offset]=0&page[limit]=30”
  },
  “data”: [
    {
      “type”: “documents”,
      “id”: “1a7be00625cb1b71cdf113b3d4d42957”,
      “attributes”: {
        “name”: “filename1”,
        “description”: “File description 1”,
        “filename”: “filename1”,
        “mkdate”: “2018-01-30T10:35:54+01:00”,
        “chdate”: “2018-01-30T10:35:54+01:00”,
        “filesize”: 17,
        “downloads”: 0,
        “priority”: 0
      },
      “relationships”: {
        “parent”: {
          “data”: {
            “type”: “document-folders”,
            “id”: “8ed90d64dfdc754e6fd6cc5bdcbbc5c9”
          },
          “links”: {
            “related”: “https://example.com/document-folders/8ed90d64dfdc754e6fd6cc5bdcbbc5c9”
          }
        },
        “range”: {
          “data”: {
            “type”: “courses”,
            “id”: “a07535cf2f8a72df33c12ddfa4b53dde”
          },
          “links”: {
            “related”: “https://example.com/courses/a07535cf2f8a72df33c12ddfa4b53dde”
          }
        },
        “owner”: {
          “data”: {
            “type”: “users”,
            “id”: “e7a0a84b161f3e8c09b4a0a2e8a58147”
          },
          “links”: {
            “related”: “https://example.com/users/e7a0a84b161f3e8c09b4a0a2e8a58147”
          }
        }
      },
      }, “links”: {
        “self”: “https://example.com/documents/1a7be00625cb1b71cdf113b3d4d42957”
      },
      “meta”: {
        “download-url”: “https://example.com/documents/1a7be00625cb1b71cdf113b3d4d42957/content”
      }
    },
    “[...]”
  ]
}

```


### HTTP Request

`GET https://example.com/document-folders/{id}/documents`

### URL parameters


|parameter|description |
|---------|------------------|
|id |the ID of the folder|


### Authorization

You can only see the documents in a folder if you would like to see the folder. In addition, the Stud.IP-usual restrictions apply: Homework orders and file permissions are taken into account accordingly.

Read out a license
--------------------

```
curl --request GET \
    --url https://example.com/document-licenses/{id} \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


```
fetch('https://example.com/document-licenses/{id}', {
    method: 'GET',
    mode: 'cors',
    headers: new Headers({
        'Authorization': `Basic ${btoa('test_author:testing')}`
    })
}).then(response => console.log(response))

```


> The request returns JSON similar to this:

```
{
  “data”: {
    “type”: “document-licenses”,
    “id”: “2”,
    “attributes”: {
      “name”: “Unlicensed license”,
      “description”: “Please specify which license the uploaded material is subject to or on which basis you are making it accessible. If this information is omitted, the unlicensed status will be indicated when downloading.",
      “student-description”: “This file contains\u00c3\u00a4material with an unlicensed license. For questions regarding use and distribution, please contact the person who uploaded this file.",
      “protected”: 2
    },
    “links”: {
      “self”: “https://example.com/document-licenses/2”
    }
  }
}

```


### HTTP Request

`GET https://example.com/document-licenses/{id}`

### URL parameters


|parameter|description |
|---------|-----------------|
|id |the ID of the license|


### Authorization

Anyone can read licenses.

TODO: Search documents
---------------------------

Searches all of a user's events for matching documents to which the API user has access.

GET /documents?filter\[search\]=

TODO: All documents of an event/institution
----------------------------------------------------

GET /{type:courses|institutes}/{id}/relationships/documents

see http://jsonapi.org/format/#fetching-relationships

TODO: Create new subfolder
-------------------------------

POST /document-folders/{id}/document-folders

TODO: Create new folder in event/institution
-------------------------------------------------------

POST /{type:courses|institutes}/{id}/document-folders

TODO: Rename folder
-----------------------

PATCH /document-folders/{id}

TODO: Delete folder
---------------------

DELETE /document-folders/{id}

TODO: Read out all licenses
----------------------------

GET /document-licenses

File area v4.0+
------------------

In Stud.IP, every user, every institution and every course has its own file area. File areas are (special) folders. Folders can contain files and folders, which in turn can contain files and folders.

There are different types of folders, which generally differ in terms of who can see them and who has read and/or write access to these folders.

Schemas
--------

### Schema “file-refs”

From the user's point of view, files in Stud.IP are resources of the type “file-refs”. Technically, however, they are references to resources of the type “files”. The latter are the actual files stored on the hard disk, which are only linked using the “file-refs”.

Put simply, you usually always work with “file-refs”.

### Attributes


|Attribute |Description |
|-----------|------------------------------------------------------------------------------------|
|name |the name of the file |
|description|an optional description of the file |
|mkdate |the creation date of the file |
|chdate |the date of the last change to the metadata ('name', 'description', ...) of the file|
|downloads |How often was this file downloaded?                                      |
|filesize |the size of the file in bytes |
|storage |TODO |


### Relations



* Relation: file
  * Description: the actual file on the hard disk
* Relation: owner
  * Description: the user who owns this file
* Relation: parent
  * Description: the folder in which this file is located
* Relation: range
  * Description: the event, the institution or the user in whose file range this file is located
* Relation: terms-of-use
  * Description: the license under which this file is made available


### Meta

The metadata of files contains the “download-link” to download the content of the file.

### Schema “files”

Unlike resources of type “file-refs”, resources of type “files” are not available via the graphical user interface. Technically, “files” are used to actually store the files on the hard disk (or a remote storage location).

Resources of type “files” only become visible through the “file-refs” link.

### Attributes


|Attribute |Description |
|---------|-----------------------------------------|
|name |the name of the file |
|mime-type|the MIME type of the file |
|size |the size of the file in bytes |
|storage |TODO |
|mkdate |the creation date of the file |
|chdate |the date of the last change to the file|


### Relations


|Relation |Description |
|---------|------------------------------------------------------------------|
|file-refs|all resources of type “file-refs” that refer to this file|
|owner |the user who owns this file |


### Type “folders”

Resources of type “folders” are folders in the traditional sense and can contain further “folders” or resources of type “file-refs”.

There are different types of “folders”. In Stud.IP, however, “standard folders” are primarily used. All operations are possible for these. For other types, the implementations themselves decide whether the operation is possible.

### Attributes


|Attribute |Description |
|--------------------|---------------------------------------------------------------|
|folder-type |the type of folder |
|name |the name of the folder |
|description |the description of the folder |
|mkdate |the creation date of the folder |
|chdate |the date the folder was last modified |
|is-visible |Can the logged-in user see the folder?                  |
|is-readable |Can the logged-in user open the folder?                |
|is-writable |Can the logged-in user create files in the folder?       |
|is-editable |Can the logged-in user edit the folder?             |
|is-subfolder-allowed|Can the logged-in user create additional folders in the folder?


### Relations



* Relation: owner
  * Description: the user who owns this folder
* Relation: parent
  * Description: the folder in which this folder is located
* Relation: range
  * Description: the event, the institution or the user in whose file range this folder is located
* Relation: folders
  * Description: the folders located in this folder
* Relation: file-refs
  * Description: the files located in this folder


### Type “terms-of-use”

Each file is subject to a license that governs its use, distribution and modification.

### Attributes


|Attribute |Description |
|-----------|------------------------------------------|
|name |the name of the license |
|description|the description of the license |
|icon |the icon used for the license |
|mkdate |the creation date of the license |
|chdate |the date the license was last modified|


### Relationships

Licenses ('terms-of-use') have no relations.

All licenses
-------------

```
curl --request GET \
    --url https://example.com/terms-of-use \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


This route requests all licenses of files registered in Stud.IP.

### HTTP Request

`GET /terms-of-use`

### Authorization

Every user may use this route.

Read out a license
--------------------

```
curl --request GET \
    --url https://example.com/terms-of-use/<ID> \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


This route can be used to read any license.

### HTTP Request

`GET /terms-of-use/{id}`


|parameter|description |
|---------|-----------------|
|id |the ID of the license|


### URL parameters

no URL parameters

### Authorization

Every user may use this route.

All files in a file range
--------------------------------

```
curl --request GET \
    --url https://example.com/<courses,institutes,users>/<ID>/file-refs \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


> The request returns JSON similar to this:

This route can be used to read _all_ files in a file range. The result is a flat list of all files, regardless of whether they belong to folders in this file range.

### HTTP Request

`GET /courses/{id}/file-refs` `GET /institutes/{id}/file-refs` `GET /users/{id}/file-refs`


|parameter|description |
|---------|----------------------------------------------------------|
|id |the ID of the event, the institution or the user|


### URL parameters


|parameter |default|description |
|------------|-------|------------------------------|
|page[offset]|0 |the offset (see pagination)|
|page[limit] |30 |the limit (see pagination) |


### Authorization

Every user can see the files of an institution. All users who have access to the event can see the files of an event. The files of a user are visible to all users, unless the user is invisible.

Otherwise, the access rules of the folders in which the files are located apply.

All folders in a file area
-------------------------------

```
curl --request GET \
    --url https://example.com/<courses,institutes,users>/<ID>/folders \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


This route can be used to read _all_ folders in a file area. The result is a flat list of all folders, regardless of whether they belong to folders in this file range.

### HTTP Request

`GET /courses/{id}/folders` `GET /institutes/{id}/folders` `GET /users/{id}/folders`


|parameter|description |
|---------|----------------------------------------------------------|
|id |the ID of the event, the institution or the user|


### URL parameter


|parameter |default|description |
|------------|-------|------------------------------|
|page[offset]|0 |the offset (see pagination)|
|page[limit] |30 |the limit (see pagination) |


### Authorization

Every user can see the folders of an institution. All users who have access to the event can see the folders of an event. Everyone can see a user's folders, unless the user is invisible.

Otherwise, the access rules of the folders in which the folders are located apply.

Create a folder
----------------------

A folder can simply be created via this route.

```
   curl --request POST \
       --url https://example.com/courses/<ID>/folders \
       --header “Content-Type: application/vnd.api+json” \
       --header “Authorization: Basic `echo -ne ‘test_dozent:testing’ | base64`” \
       --data '{“data”: {“type”: “folders”, “attributes”: {“name”: “Name of the folder”}, “relationships”: {“parent”: {“data”: {“type”: “folders”, “id”:“<any-folder-id>”}}}}}'

```


### HTTP Request

`POST /courses/{id}/folders` `POST /institutes/{id}/folders` `POST /users/{id}/folders`


|parameter|description |
|---------|----------------------------------------------------------|
|id |the ID of the event, the institution or the user|


The request body contains a “JSONAPI resource object” of the type “folders”. Name and parent containing folder are required: The attribute “name” and the relation “parent”, which refers to a “folders” object, are mandatory.

### URL parameters

no parameters

### Authorization

Whether a folder may be created is decided by the respective implementation of the target folder.

Reading a file
-------------------

```
curl --request GET \
    --url https://example.com/file-refs/<ID> \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


This route can be used to read a file.

### HTTP request

`GET /file-refs/{id}`


|parameter|description |
|---------|----------------|
|id |the ID of the file|


### URL parameters

no parameters

### Authorization

The parent folder decides whether a file may be read.

```
curl --request PATCH \
    --url https://example.com/file-refs/<ID> \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \
    --header “Content-Type: application/vnd.api+json” \
    --data '{“data”: {“type”: “file-refs”, “id”:“<id-of-file>”, \
             “attributes”:{“name”: “new-name.jpg”}}}'

```


This route can be used to change the name, description and/or license of a file. To do this, the customized “resource object” is sent to this route as is typical for JSONAPI.

### HTTP request

`PATCH /file-refs/{id}`


|parameter|description |
|---------|----------------|
|id |the ID of the file|


The request body contains the modified “resource object”.

### URL parameters

no URL parameters

### Authorization

The parent folder decides whether a file may be modified.

Delete a file
-------------------

```
curl --request DELETE \
    --url https://example.com/file-refs/<ID> \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


This route deletes a file.

### HTTP Request

`DELETE /file-refs/{id}`


|parameter|description |
|---------|----------------|
|id |the ID of the file|


### URL parameters

no URL parameters

### Authorization

The parent folder decides whether a file can be deleted.

Read license of a file
---------------------------

```
curl --request GET \
    --url https://example.com/file-refs/<ID>/relationships/terms-of-use \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


To read the relation of a file to a license, use this route.

### HTTP Request

`GET /file-refs/<ID>/relationships/terms-of-use`


|parameter|description |
|---------|----------------|
|id |the ID of the file|


### URL parameters

no URL parameters

### Authorization

The parent folder of the file decides.

Change the license of a file
--------------------------

```
curl --request PATCH \
    --url https://example.com/file-refs/<ID>/relationships/terms-of-use \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \
    --header “Content-Type: application/vnd.api+json” \
    --data '{“data”: {“type”: “terms-of-use”, “id”: “<id-of-license>”}}'

```


To change the relation of a file to a license, use this route. Deleting the relation to the file is excluded.

### HTTP request

`PATCH /file-refs/<ID>/relationships/terms-of-use`


|parameter|description |
|---------|----------------|
|id |the ID of the file|


The request body must contain a “resource identifier” of type “terms-of-use”.

### URL parameters

no URL parameters

### Authorization

The parent folder of the file decides.

Reading the ETag of a file
-----------------------------

```
curl --request HEAD \
    --url https://example.com/file-refs/<ID>/content \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


To get a fingerprint (ETag) of the actual content of a file, you can call this non-JSON API route.

### HTTP request

`HEAD /file-refs/{id}/content`


|parameter|description |
|---------|----------------|
|id |the ID of the file|


### URL parameters

no URL parameters

### Authorization

The parent folder of the file decides.

Download a file
------------------------

```
curl --request GET \
    --url https://example.com/file-refs/<ID>/content \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


This route can be used to download the content of a file.

### HTTP Request

`GET /file-refs/{id}/content`


|parameter|description |
|---------|----------------|
|id |the ID of the file|


The request can include an ETag header to avoid redundant data transmission.

### URL parameters

No URL parameters

### Authorization

The parent folder of the file decides.

Updating the content of a file
--------------------------------

```
curl --request POST --url https://example.com/file-refs/<ID>/content \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \
    -F 'myfile=@/path/to/local/file'

```


This route can be used to overwrite the content of an existing file. A single “multipart/form-data”-encoded file is sent to this route.

### HTTP request

`POST /file-refs/{id}/content`

The request body must then contain a “multipart/form-data”-encoded file.

### URL parameters

no URL parameters

### Authorization

The parent folder of the file decides.

Read out a folder
---------------------

```
curl --request GET \
    --url https://example.com/folders/<ID> \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


With this route you can read the data of a folder.

### HTTP Request

`GET /folders/{id}`


|parameter|description |
|---------|------------------|
|id |the ID of the folder|


### URL parameters

no URL parameters

### Authorization

The type of folder determines the authorization.

Change a folder
--------------------

```
curl --request PATCH \
    --url https://example.com/folders/<ID> \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \
    --header “Content-Type: application/vnd.api+json” \
    --data '{“data”: {“type”: “folders”, “id”:“<id-of-license>”, \
             “attributes”:{“name”: “New name”}}}'

```


This route can be used to change the name and/or description. You can also move the folder to another folder. To do this, change the “parent” relation.

### HTTP request

`PATCH /folders/{id}`


|parameter|description |
|---------|------------------|
|id |the ID of the folder|


### URL parameters

no URL parameters

### Authorization

The type of folder determines the authorization.

Delete a folder
---------------------

```
curl --request DELETE \
    --url https://example.com/folders/<ID> \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


With this route you can delete a folder.

### HTTP Request

`DELETE /folders/{id}`


|parameter|description |
|---------|------------------|
|id |the ID of the folder|


### URL parameters

no URL parameters

### Authorization

The type of folder determines the authorization.

All files in a folder
--------------------------

```
curl --request GET \
    --url https://example.com/folders/<ID>/file-refs \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


With this route you get a list of all files that are located directly in a folder.

### HTTP request

`GET /folders/{id}/file-refs`


|parameter|description |
|---------|------------------|
|id |the ID of the folder|


### URL parameter


|parameter |default|description |
|------------|-------|------------------------------|
|page[offset]|0 |the offset (see pagination)|
|page[limit] |30 |the limit (see pagination) |


### Authorization

The implementation of the folder determines whether you are allowed to see the list of files in the folder.

All folders of a folder
-------------------------

```
curl --request GET \
    --url https://example.com/folders/<ID>/folders \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


With this route you get a list of all folders that are located directly in a folder.

### HTTP request

`GET /folders/{id}/folders`


|parameter|description |
|---------|------------------|
|id |the ID of the folder|


### URL parameter


|parameter |default|description |
|------------|-------|------------------------------|
|page[offset]|0 |the offset (see pagination)|
|page[limit] |30 |the limit (see pagination) |


### Authorization

The implementation of the folder determines whether you are allowed to see the list of folders in a folder.

Create a file
--------------------

A file is always created in a folder. As files consist of metadata **and** content, the creation of a file must take place in two steps. Either

* first upload the content and then adjust the metadata (such as description and license) or
* first create the file with the metadata and then upload the content.

### Variant a.

```
curl --request POST --url “https://example.com/folders/<ID>/file-refs” \
     -F 'file=@/pfad/zu/einer-neuen-datei.jpg' \
     --header “Authorization: Basic `echo -ne ‘test_dozent:testing’ | base64`”

```


First you send a `POST`\-request with `Content-Type: multipart/form-data` and the file in the request body to the specified URL.

If successful, you receive a status code 201 and a `Location`\ header, which takes you to the newly created document in the JSON:API.

The _filename_ is taken from the upload by default and is also used for the name of the file.

If you want to use a different file name, you can use an HTTP header: `Slug: neu-dateiname.txt`.

The JSON:API representation of the uploaded file is obtained via the URL from the `Location`\ header received.

Modifications to the metadata (such as description etc.) can now be made with a (JSON:API-typical) `PATCH`\ request to this route.

### Variant b.

```
curl --request POST --url https://example.com/folders/<ID>/file-refs \
    --header “Content-Type: application/vnd.api+json” \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \
    --data '{“data”: { “type”: “file-refs”, “attributes”: { “name”: “iason.txt”, “description”: “Iason's CV”}, “relationships”:{ “terms-of-use”: { “data”: { “type”: “terms-of-use”, “id”: “FREE_LICENSE”}}}}}'

```


First, send a `POST`\ request with `Content-Type: application/vnd.api+json` to the URL.

The request body must then contain a JSON:API-typical representation of the new file. If successful, you will then receive a representation of the newly created file, which currently has no content.

The content must therefore be uploaded in a second request. To do this, a `POST`\ request is sent to the `download-url` as described under “Updating the content of a file”.

### HTTP request

`POST /folders/{id}/file-refs`

The request body then contains either a “multipart/form-data”-encoded file or a JSON API-specific “resource object”.

If you send a JSON-API “resource object”, the relation `terms-of-use` (the license) **must** be included. No files can be created without a license.

### URL parameter


|Parameter|Description |
|---------|------------------|
|id |the ID of the folder|


### Authorization

The implementation of the folder determines whether you are allowed to create a file.

Copying a file
-------------------

To copy a file, use [“variant b.”](#variante-b) to create files.

First you need the “resource identifier” of the `file` relation of the file to be copied. Then you send a JSON API “resource object” to the URL for creating a file and set this “resource identifier” as the relation `file` of the new file.

If you are the owner of the source file, the reference to the `file` remains. If you are not the owner of the source file, the `file` is also copied and you become its owner.

Copying a folder
---------------------

```
curl -F “destination=<destination-ID>” \
     --url “https://example.com/folders/<source-ID>/copy” \
     --header “Authorization: Basic `echo -ne ‘test_dozent:testing’ | base64`”

```


This route is used to copy a folder, but it is not JSON-API-compliant. For this purpose, a POST request is sent to the route of the folder, in the request body of which the target folder is specified. The request body must be encoded by “multipart/form-data”.

### HTTP request

POST /folders/{id}/copy`

The “Content-Type” of the request must be “multipart/form-data”. The request body must contain the ID of the destination folder under the “destination” key.

If the request was successful, you will receive a status code 201 and a `Location`\ header pointing to the new, copied folder.

### Authorization

Any user who is authorized to open the source folder and write to the destination folder can call up this route.

Create a folder
----------------------

```
curl --request POST \
    --url https://example.com/folders/<ID>/folders \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \
    --data '{“data”: { “type”: “folders”, “attributes”: {“name”: “New folder”}}}'

```


With this route you can create a new folder.

### HTTP Request

`POST /folders/{id}/folders`


|parameter|description |
|---------|----------------------------------|
|id |the ID of the parent folder|


### URL parameters

no URL parameters

### Authorization

The implementation of the parent folder determines whether you are allowed to create a folder.

Reading a “file”
-------------------

```
curl --request GET \
    --url https://example.com/files/<ID> \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


The files mentioned in the routes above are technically only references to actual files on the hard disk or other. The actual files can also be read. This route is used for this.

### HTTP request

`GET /files/{id}`


|parameter|description |
|---------|------------------|
|id |the ID of the “files”|


### URL parameters

no URL parameters

### Authorization

A user can see a “file” if one of the files referring to it can be seen by the user.

All files of a “file”
--------------------------

```
curl --request GET \
    --url https://example.com/files/<ID>/file-refs \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


This route can be used to read all files that refer to this “file”.

### HTTP request

`GET /files/{id}/file-refs`


|parameter|description |
|---------|------------------|
|id |the ID of the “files”|


### URL parameters

no URL parameters

### Authorization

The route can be called meaningfully if one of the files referring to it can be seen.

All file IDs of a “file”
----------------------------

```
curl --request GET \
    --url https://example.com/files/<ID>/relationships/file-refs \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


This route is used to get all IDs of the files that refer to this “file”.

### HTTP request

`GET /files/{id}/relationships/file-refs`


|parameter|description |
|---------|------------------|
|id |the ID of the “files”|


### URL parameters

no URL parameters

### Authorization

The route can be called meaningfully if you can see one of the files referring to the “file”.

Forum
-----

The Stud.IP forum offers the possibility to create, comment and categorize posts. Each forum is linked to exactly one course. The schemes are divided into forum categories and forum entries.

Schema “forum-categories”
-------------------------

Categories for entries have a name and indicate the hierarchy of the forum based on their position.

### Attributes


|Attribute|Description |
|--------|------------------------|
|title |name of a category |
|position|Position of a category|


### Relations


|Relation|Description |
|--------|-----------------------------------------------------|
|course |The course of the forum in which the category is created|
|entries |All forum entries of a forum category |


Schema “forum-entries”
----------------------

Forum entries are located at different levels. They can be created directly in categories as topics or linked to existing entries.

### Attributes


|Attribute|Description |
|--------|-----------------------------------------------------------|
|title |Name of an entry (should only be displayed for topics)|
|content |Details the content of an entry |
|area |This attribute is included (but is usually '0') |


### Relations


|Relation|Description |
|--------|---------------------------------------|
|category|The forum category of the forum entry |
|entries |All subentries of a forum entry|


Read all forum categories of a course
-------------------------------------------

GET /courses/{id}/forum-categories


|parameters|description |
|---------|-----------------|
|id |The ID of the course|


```
   curl --request GET \
       --url https://example.com/courses/<COURSE-ID>/forum-categories \
       --header “Content-Type: application/vnd.api+json” \
       --header “Authorization: Basic `echo -ne ‘test_autor:testing’ | base64`” \
       --data

```


### Authorization

The user should be a member of the corresponding course.

> The request returns JSON similar to this:

```
{
  “data”: [
    {
      “type”: “forum-categories”,
      “id”: “d6b887a73f024cf31b4a01f41531b809”,
      “attributes”: {
        “title”: “NewStuff”,
        “position”: 0
      },
      “relationships”: {
        “course”: {
          “data”: {
            “type”: “courses”,
            “id”: “1b7d3834e42c1569947e0eab7b63ed19”
          },
          “links”: {
            “related”: “/stud35/plugins.php/argonautsplugin/courses/1b7d3834e42c1569947e0eab7b63ed19”
          }
        }
      },
      “links”: {
        “self”: “/stud35/plugins.php/argonautsplugin/forum-categories/d6b887a73f024cf31b4a01f41531b809”
      }
    },
    {
      “type”: “forum-categories”,
      “id”: “3710de2efd59869ab7ed7e410f70947f”,
      “attributes”: {
        “title”: “CatCreateRoute”,
        “position”: 1
      },
      “relationships”: {
        “course”: {
          “data”: {
            “type”: “courses”,
            “id”: “1b7d3834e42c1569947e0eab7b63ed19”
          },
          “links”: {
            “related”: “/stud35/plugins.php/argonautsplugin/courses/1b7d3834e42c1569947e0eab7b63ed19”
          }
        }
      },
      “links”: {
        “self”: “/stud35/plugins.php/argonautsplugin/forum-categories/3710de2efd59869ab7ed7e410f70947f”
      }
    },
    {
      “type”: “forum-categories”,
      “id”: “7684942d4a1d3f8ab0752165e22c31a6”,
      “attributes”: {
        “title”: “TESTECASE ”,
        “position”: 2
      },
      “relationships”: {
        “course”: {
          “data”: {
            “type”: “courses”,
            “id”: “1b7d3834e42c1569947e0eab7b63ed19”
          },
          “links”: {
            “related”: “/stud35/plugins.php/argonautsplugin/courses/1b7d3834e42c1569947e0eab7b63ed19”
          }
        }
      },
      “links”: {
        “self”: “/stud35/plugins.php/argonautsplugin/forum-categories/7684942d4a1d3f8ab0752165e22c31a6”
      }
    },
    {
      “type”: “forum-categories”,
      “id”: “4ca16225a42c94957c4129da5f0bef2d”,
      “attributes”: {
        “title”: “CatCreateRoute”,
        “position”: 3
      },
      “relationships”: {
        “course”: {
          “data”: {
            “type”: “courses”,
            “id”: “1b7d3834e42c1569947e0eab7b63ed19”
          },
          “links”: {
            “related”: “/stud35/plugins.php/argonautsplugin/courses/1b7d3834e42c1569947e0eab7b63ed19”
          }
        }
      },
      “links”: {
        “self”: “/stud35/plugins.php/argonautsplugin/forum-categories/4ca16225a42c94957c4129da5f0bef2d”
      }
    },
    {
      “type”: “forum-categories”,
      “id”: “1b7d3834e42c1569947e0eab7b63ed19”,
      “attributes”: {
        “title”: “General”,
        “position”: 4
      },
      “relationships”: {
        “course”: {
          “data”: {
            “type”: “courses”,
            “id”: “1b7d3834e42c1569947e0eab7b63ed19”
          },
          “links”: {
            “related”: “/stud35/plugins.php/argonautsplugin/courses/1b7d3834e42c1569947e0eab7b63ed19”
          }
        }
      },
      “links”: {
        “self”: “/stud35/plugins.php/argonautsplugin/forum-categories/1b7d3834e42c1569947e0eab7b63ed19”
      }
    }
  ]
}

```


Read a forum category
-----------------------------

GET /forum-categories/{id}


|parameter|description |
|---------|--------------------|
|id |The ID of the category|


```
   curl --request GET \
       --url https://example.com/forum-categories/<FORUM-CATEGORY-ID> \
       --header “Content-Type: application/vnd.api+json” \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \
       --data

```


### Authorization

The user should be a member of the corresponding course.

> The request returns JSON similar to this:

```
{
“data”: {
“type”: “forum-categories”,
“id”: “1b7d3834e42c1569947e0eab7b63ed19”,
“attributes”: {
“title”: “General”,
“position”: 4
},
“relationships”: {
“course”: {
“data”: {
“type”: “courses”,
“id”: “1b7d3834e42c1569947e0eab7b63ed19”
},
“links”: {
“related”: “/stud35/plugins.php/argonautsplugin/courses/1b7d3834e42c1569947e0eab7b63ed19”
}
}
},
“links”: {
“self”: “/stud35/plugins.php/argonautsplugin/forum-categories/1b7d3834e42c1569947e0eab7b63ed19”
}
}
}

```


Read out a forum entry
----------------------------

GET /forum-entries/{id}


|parameter|description |
|---------|------------------|
|id |The ID of the entry|


```
  curl --request GET \
      --url https://example.com/forum-entries/<FORUM-ENTRY-ID> \
      --header “Content-Type: application/vnd.api+json” \
      --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \
      --data

```


### Authorization

The user should be a member of the corresponding course.

> The request returns JSON similar to this:

```
{
  “data”: {
    “type”: “forum-entries”,
    “id”: “1b7d3834e42c1569947e0eab7b63ed19”,
    “attributes”: {
      “title”: “Overview”,
      “area”: 0,
      “content”: “”
    },
    “relationships”: {
      “category”: {
        “data”: {
          “type”: “forum-categories”,
          “id”: null
        },
        “links”: {
          “related”: “/stud35/plugins.php/argonautsplugin/forum-categories/”
        }
      },
      “child-entries”: {
        “data”: [
          {
            “type”: “forum-entries”,
            “id”: “2e6ff68d79c5e3f3ed24bd0274865e42”
          },
          {
            “type”: “forum-entries”,
            “id”: “3e0ec8e69afe2502763730e17954d340”
          },
          {
            “type”: “forum-entries”,
            “id”: “783e1b783a76f109eeb5fc19c43c2d08”
          },
          {
            “type”: “forum-entries”,
            “id”: “9af47a2c1463b12a35e3a7c3a10bd53c”
          },
          {
            “type”: “forum-entries”,
            “id”: “a5e119fc5b8cfc549ab9cc985e8609a1”
          },
          {
            “type”: “forum-entries”,
            “id”: “b21ca75f9562d3a5751babaac49bbc9a”
          },
          {
            “type”: “forum-entries”,
            “id”: “c2e21dfa7d071fb6f40ed29271f926aa”
          },
          {
            “type”: “forum-entries”,
            “id”: “f5f8ea3da6fd945eb92dd0d1e1193132”
          }
        ],
        “links”: {
          “related”: “/stud35/plugins.php/argonautsplugin/forum-entries/1b7d3834e42c1569947e0eab7b63ed19/child-entries”
        }
      }
    },
    “links”: {
      “self”: “/stud35/plugins.php/argonautsplugin/forum-entries/1b7d3834e42c1569947e0eab7b63ed19”
    }
  }
}

```


Read all forum entries of a category
---------------------------------------------

GET /forum-categories/{id}/entries


|parameter|description |
|---------|--------------------|
|id |The ID of the category|


```
  curl --request GET \
      --url https://example.com/forum-categories/<CATEGORY-ID>/entries \
      --header “Content-Type: application/vnd.api+json” \
      --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \
      --data

```


### Authorization

The user should be a member of the corresponding course.

> The request returns JSON similar to this:

```
{
  “data”: {
    “type”: “forum-entries”,
    “id”: “1b7d3834e42c1569947e0eab7b63ed19”,
    “attributes”: {
      “title”: “Overview”,
      “area”: 0,
      “content”: “”
    },
    “relationships”: {
      “category”: {
        “data”: {
          “type”: “forum-categories”,
          “id”: null
        },
        “links”: {
          “related”: “/stud35/plugins.php/argonautsplugin/forum-categories/”
        }
      },
      “child-entries”: {
        “data”: [
          {
            “type”: “forum-entries”,
            “id”: “2e6ff68d79c5e3f3ed24bd0274865e42”
          },
          {
            “type”: “forum-entries”,
            “id”: “3e0ec8e69afe2502763730e17954d340”
          },
          {
            “type”: “forum-entries”,
            “id”: “783e1b783a76f109eeb5fc19c43c2d08”
          },
          {
            “type”: “forum-entries”,
            “id”: “9af47a2c1463b12a35e3a7c3a10bd53c”
          },
          {
            “type”: “forum-entries”,
            “id”: “a5e119fc5b8cfc549ab9cc985e8609a1”
          },
          {
            “type”: “forum-entries”,
            “id”: “b21ca75f9562d3a5751babaac49bbc9a”
          },
          {
            “type”: “forum-entries”,
            “id”: “c2e21dfa7d071fb6f40ed29271f926aa”
          },
          {
            “type”: “forum-entries”,
            “id”: “f5f8ea3da6fd945eb92dd0d1e1193132”
          }
        ],
        “links”: {
          “related”: “/stud35/plugins.php/argonautsplugin/forum-entries/1b7d3834e42c1569947e0eab7b63ed19/child-entries”
        }
      }
    },
    “links”: {
      “self”: “/stud35/plugins.php/argonautsplugin/forum-entries/1b7d3834e42c1569947e0eab7b63ed19”
    }
  }
}

```


Read all subentries of a forum entry
------------------------------------------------

GET /forum-entries/{id}/entries


|parameter|description |
|---------|-------------------|
|id |The ID of the entry|


```
  curl --request GET \
      --url https://example.com/forum-entries/<FORUM-ENTRY-ID>/entries \
      --header “Content-Type: application/vnd.api+json” \
      --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \
      --data

```


### Authorization

The user should be a member of the corresponding course.

> The request returns JSON similar to this:

```
{
  “data”: {
    “type”: “forum-entries”,
    “id”: “1b7d3834e42c1569947e0eab7b63ed19”,
    “attributes”: {
      “title”: “Overview”,
      “area”: 0,
      “content”: “”
    },
    “relationships”: {
      “category”: {
        “data”: {
          “type”: “forum-categories”,
          “id”: null
        },
        “links”: {
          “related”: “/stud35/plugins.php/argonautsplugin/forum-categories/”
        }
      },
      “child-entries”: {
        “data”: [
          {
            “type”: “forum-entries”,
            “id”: “2e6ff68d79c5e3f3ed24bd0274865e42”
          },
          {
            “type”: “forum-entries”,
            “id”: “3e0ec8e69afe2502763730e17954d340”
          },
          {
            “type”: “forum-entries”,
            “id”: “783e1b783a76f109eeb5fc19c43c2d08”
          },
          {
            “type”: “forum-entries”,
            “id”: “9af47a2c1463b12a35e3a7c3a10bd53c”
          },
          {
            “type”: “forum-entries”,
            “id”: “a5e119fc5b8cfc549ab9cc985e8609a1”
          },
          {
            “type”: “forum-entries”,
            “id”: “b21ca75f9562d3a5751babaac49bbc9a”
          },
          {
            “type”: “forum-entries”,
            “id”: “c2e21dfa7d071fb6f40ed29271f926aa”
          },
          {
            “type”: “forum-entries”,
            “id”: “f5f8ea3da6fd945eb92dd0d1e1193132”
          }
        ],
        “links”: {
          “related”: “/stud35/plugins.php/argonautsplugin/forum-entries/1b7d3834e42c1569947e0eab7b63ed19/child-entries”
        }
      }
    },
    “links”: {
      “self”: “/stud35/plugins.php/argonautsplugin/forum-entries/1b7d3834e42c1569947e0eab7b63ed19”
    }
  }
}

```


\_\_

Create a category within a course
---------------------------------------------

POST /courses/{id}/forum-categories


|parameter|description |
|---------|-----------------|
|id |The ID of the course|


```
  curl --request POST \
      --url https://example.com/courses/<COURSE-ID>/categories \
      --header “Content-Type: application/vnd.api+json” \
      --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \
      --data
      '{“data”: {“type”: “forum-categories”, “attributes”: {“title”: “CreateCategoryTest”, “content”: “works”}
  }
}'


```


### Authorization

The user should be a member of the corresponding course.

> The request returns JSON similar to this:

```
{
“data”: {
“type”: “forum-categories”,
“id”: “1b7d3834e42c1569947e0eab7b63ed19”,
“attributes”: {
“title”: “General”,
“position”: 4
},
“relationships”: {
“course”: {
“data”: {
“type”: “courses”,
“id”: “1b7d3834e42c1569947e0eab7b63ed19”
},
“links”: {
“related”: “/stud35/plugins.php/argonautsplugin/courses/1b7d3834e42c1569947e0eab7b63ed19”
}
}
},
“links”: {
“self”: “/stud35/plugins.php/argonautsplugin/forum-categories/1b7d3834e42c1569947e0eab7b63ed19”
}
}
}

```


Post an entry in a category
--------------------------------------

POST /forum-categories/{id}/entries


|parameter|description |
|---------|--------------------|
|id |The ID of the category|


```
  curl --request POST \
      --url https://example.com/forum-entries/<FORUM-CATEGORY-ID>/entries \
      --header “Content-Type: application/vnd.api+json” \
      --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \
      --data
      '{“data”: {“type”: “forum-entries”, “attributes”: {“title”: “TestTheRoute”, “content”: “works!”}}}'


```


### Authorization

The user should be a member of the corresponding course.

> The request returns JSON similar to this:

```
{
  “data”: {
    “type”: “forum-entries”,
    “id”: “1b7d3834e42c1569947e0eab7b63ed19”,
    “attributes”: {
      “title”: “Overview”,
      “area”: 0,
      “content”: “”
    },
    “relationships”: {
      “category”: {
        “data”: {
          “type”: “forum-categories”,
          “id”: null
        },
        “links”: {
          “related”: “/stud35/plugins.php/argonautsplugin/forum-categories/”
        }
      },
      “child-entries”: {
        “data”: [
          {
            “type”: “forum-entries”,
            “id”: “2e6ff68d79c5e3f3ed24bd0274865e42”
          },
          {
            “type”: “forum-entries”,
            “id”: “3e0ec8e69afe2502763730e17954d340”
          },
          {
            “type”: “forum-entries”,
            “id”: “783e1b783a76f109eeb5fc19c43c2d08”
          },
          {
            “type”: “forum-entries”,
            “id”: “9af47a2c1463b12a35e3a7c3a10bd53c”
          },
          {
            “type”: “forum-entries”,
            “id”: “a5e119fc5b8cfc549ab9cc985e8609a1”
          },
          {
            “type”: “forum-entries”,
            “id”: “b21ca75f9562d3a5751babaac49bbc9a”
          },
          {
            “type”: “forum-entries”,
            “id”: “c2e21dfa7d071fb6f40ed29271f926aa”
          },
          {
            “type”: “forum-entries”,
            “id”: “f5f8ea3da6fd945eb92dd0d1e1193132”
          }
        ],
        “links”: {
          “related”: “/stud35/plugins.php/argonautsplugin/forum-entries/1b7d3834e42c1569947e0eab7b63ed19/child-entries”
        }
      }
    },
    “links”: {
      “self”: “/stud35/plugins.php/argonautsplugin/forum-entries/1b7d3834e42c1569947e0eab7b63ed19”
    }
  }
}

```


Post an entry under an entry
----------------------------------------

POST /forum-entries/{id}/entries


|parameter|description |
|---------|-------------------|
|id |The ID of the entry|


```
  curl --request POST \
      --url https://example.com/forum-entries/<FORUM-ENTRY-ID>/entries \
      --header “Content-Type: application/vnd.api+json” \
      --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \
      --data
      '{“data”: {“type”: “forum-entries”, “attributes”: {“title”: “TestTheRoute”, “content”: “works!”}}}'


```


### Authorization

The user should be a member of the corresponding course.

> The request returns JSON similar to this:

```
{
  “data”: {
    “type”: “forum-entries”,
    “id”: “1b7d3834e42c1569947e0eab7b63ed19”,
    “attributes”: {
      “title”: “Overview”,
      “area”: 0,
      “content”: “”
    },
    “relationships”: {
      “category”: {
        “data”: {
          “type”: “forum-categories”,
          “id”: null
        },
        “links”: {
          “related”: “/stud35/plugins.php/argonautsplugin/forum-categories/”
        }
      },
      “child-entries”: {
        “data”: [
          {
            “type”: “forum-entries”,
            “id”: “2e6ff68d79c5e3f3ed24bd0274865e42”
          },
          {
            “type”: “forum-entries”,
            “id”: “3e0ec8e69afe2502763730e17954d340”
          },
          {
            “type”: “forum-entries”,
            “id”: “783e1b783a76f109eeb5fc19c43c2d08”
          },
          {
            “type”: “forum-entries”,
            “id”: “9af47a2c1463b12a35e3a7c3a10bd53c”
          },
          {
            “type”: “forum-entries”,
            “id”: “a5e119fc5b8cfc549ab9cc985e8609a1”
          },
          {
            “type”: “forum-entries”,
            “id”: “b21ca75f9562d3a5751babaac49bbc9a”
          },
          {
            “type”: “forum-entries”,
            “id”: “c2e21dfa7d071fb6f40ed29271f926aa”
          },
          {
            “type”: “forum-entries”,
            “id”: “f5f8ea3da6fd945eb92dd0d1e1193132”
          }
        ],
        “links”: {
          “related”: “/stud35/plugins.php/argonautsplugin/forum-entries/1b7d3834e42c1569947e0eab7b63ed19/child-entries”
        }
      }
    },
    “links”: {
      “self”: “/stud35/plugins.php/argonautsplugin/forum-entries/1b7d3834e42c1569947e0eab7b63ed19”
    }
  }
}

```


Update a category
-----------------------------

PATCH /forum-categories/{id}


|parameter|description |
|---------|--------------------|
|id |The ID of the category|


```
  curl --request PATCH \
      --url https://example.com/forum-categories/<FORUM-CATEGORY-ID> \
      --header “Content-Type: application/vnd.api+json” \
      --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \
      --data
      '{“data”: {“type”: “forum-categories”, “attributes”: {“title”: “UpdateCategory”, “content”: “time for a change”}


```


### Authorization

The user should be a member of the corresponding course. The user should have the appropriate admin rights or be the creator of the category

> The request returns JSON similar to this:

```
{
“data”: {
“type”: “forum-categories”,
“id”: “1b7d3834e42c1569947e0eab7b63ed19”,
“attributes”: {
“title”: “General”,
“position”: 4
},
“relationships”: {
“course”: {
“data”: {
“type”: “courses”,
“id”: “1b7d3834e42c1569947e0eab7b63ed19”
},
“links”: {
“related”: “/stud35/plugins.php/argonautsplugin/courses/1b7d3834e42c1569947e0eab7b63ed19”
}
}
},
“links”: {
“self”: “/stud35/plugins.php/argonautsplugin/forum-categories/1b7d3834e42c1569947e0eab7b63ed19”
}
}
}

```


Update a forum entry
---------------------------------

PATCH /forum-entries/{id}


|parameter|description |
|---------|-------------------|
|id |The ID of the entry|


```
  curl --request PATCH \
      --url https://example.com/forum-entries/<FORUM-ENTRY-ID> \
      --header “Content-Type: application/vnd.api+json” \
      --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \
      --data
      '{“data”: {“type”: “forum-entries”, “attributes”: {“title”: “Update an entry”, “content”: “time for a change”}}}'


```


\### Authorization The user should be a member of the corresponding course. The user should have the appropriate admin rights or be the creator of the entry

> The request returns JSON similar to this:

```
{
“data”: {
“type”: “forum-categories”,
“id”: “1b7d3834e42c1569947e0eab7b63ed19”,
“attributes”: {
“title”: “General”,
“position”: 4
},
“relationships”: {
“course”: {
“data”: {
“type”: “courses”,
“id”: “1b7d3834e42c1569947e0eab7b63ed19”
},
“links”: {
“related”: “/stud35/plugins.php/argonautsplugin/courses/1b7d3834e42c1569947e0eab7b63ed19”
}
}
},
“links”: {
“self”: “/stud35/plugins.php/argonautsplugin/forum-categories/1b7d3834e42c1569947e0eab7b63ed19”
}
}
}

```


Remove a forum category
------------------------------

DELETE /forum-categories/{id}


|parameter|description |
|---------|--------------------|
|id |The ID of the category|


```
  curl --request DELETE \
    --url https://example.com/forum-categories/<FORUM-CATEGORY-ID> \
    --header “Content-Type: application/vnd.api+json” \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \
    --data

```


### Authorization

The user should be a member of the corresponding course. The user should have the appropriate admin rights or be the creator of the category

Remove a forum entry
-----------------------------

DELETE /forum-categories/{id}


|parameter|description |
|---------|-------------------|
|id |The ID of the entry|


```
curl --request DELETE \
    --url https://example.com/forum-entries/<FORUM-ENTRY-ID> \
    --header “Content-Type: application/vnd.api+json” \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \
    --data

```


### Authorization

The user should be a member of the corresponding course. The user should have the appropriate admin rights or be the creator of the entry

Facilities
-------------

The institutions of the Stud.IP installation can be queried with the following routes.

Scheme 'institutes'
-------------------

All institutions are mapped in Stud.IP with this schema. The `id` corresponds to the `Institut_id` used in Stud.IP. The type is `institutes`.

### Attributes


|Attribute|Description |
|--------|------------------------------------------------------------|
|name |the institution name |
|city |the city in which the institution is located |
|street |the address (street) of the facility |
|phone |the telephone number of the facility |
|fax |the fax number of the facility |
|url |the URL of the institution's website |
|mkdate |the creation date of the institution in Stud.IP |
|chdate |the last change date of the institution data in Stud.IP|


### relations

no relations

Schema 'institute-memberships'
------------------------------

Membership of an institution is mapped in Stud.IP with this schema.

### Attributes


|Attribute |Description |
|------------|---------------------------------------------------|
|permission |the role of the user in the institution |
|office-hours|the office hours of the user with regard to the facility |
|location |the user's room/location in relation to the facility |
|phone |the user's telephone number for the facility|
|fax |the fax number of the user regarding the facility |


### Relations


|Relation |Description |
|---------|-------------------------------------|
|institute|the institution of this membership|
|user |the user of this membership |


All institutions
------------------

This endpoint provides all institutions in Stud.IP that the JSON:API user is also allowed to see in Stud.IP itself with his credentials. The output is paginated and can be expanded by specifying offset and limit.

### HTTP Request

GET /institutes

```
   curl --request GET \
       --url https://example.com/institutes \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \

```


### URL parameters


|Parameter |Default|Description|
|------------|-------|------------|
|page[offset]|0 |the offset |
|page[limit] |30 |the limit |


### Authorization

Any user may use this route.

A facility
----------------

```
   curl --request GET \
       --url https://example.com/institutes/<INSTITUTE-ID> \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \

```


A specific institution can simply be read via this route.

### HTTP request

`GET /institutes/{id}`


|parameter|description |
|---------|--------------------|
|id |The ID of the institution|


### URL parameters

no URL parameters

### Authorization

Any user may use this route.

A membership
-------------------

```
   curl --request GET \
       --url https://example.com/institute-memberships/<ID> \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \

```


This route can be used to read a membership in an institution.

### HTTP Request

`GET /institute-memberships/{id}`


|parameter|description |
|---------|-------------------------|
|id |The ID of the membership|


### URL parameters

no URL parameters

### Authorization

Memberships can only be read by the user themselves.

Contacts
--------

Users can remember other users as contacts in Stud.IP. No new resource type is required for this.

All contacts
-------------

```
curl --request GET \
    --url https://example.com/users/<ID>/contacts \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


With this route all contacts of a user can be read.

### HTTP Request

`GET /users/{id}/contacts`


|parameter|description |
|---------|------------------|
|id |the ID of the user|


### URL parameters

no URL parameters

### Authorization

Each user can see their own contacts.

All contact IDs of a user
-----------------------------

```
curl --request GET \
    --url https://example.com/users/<ID>/relationships/contacts \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


This route can be used to read all IDs of a user's contacts.

(see http://jsonapi.org/format/#fetching-relationships)

### HTTP Request

`GET /users/{id}/relationships/contacts`


|parameter|description |
|---------|------------------|
|id |the ID of the user|


### URL parameters

no URL parameters

### Authorization

Each user can see their own contacts.

Set a user's contacts
-----------------------------

```
curl --request PATCH \
    --url https://example.com/users/<ID>/relationships/contacts \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \
    --header “Content-Type: application/vnd.api+json” \
    --data '{“data”: [ \
        {“type”: “users”, “id”:“<id1>”}, \
        {“type”: “users”, “id”:“<id2>”}, \
        {“type”: “users”, “id”:“<id3>”} \
        ]}'

```


With this route you can set all contacts of a user.

(see http://jsonapi.org/format/#crud-updating-to-many-relationships)

### HTTP Request

`PATCH /users/{id}/relationships/contacts`


|parameter|description |
|---------|------------------|
|id |the ID of the user|


### URL parameters

no URL parameters

### Authorization

Each user can set their own contacts.

Add contacts of a user
----------------------------------

```
curl --request POST \
    --url https://example.com/users/<ID>/relationships/contacts \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \
    --header “Content-Type: application/vnd.api+json” \
    --data '{“data”: [ \
        {“type”: “users”, “id”:“<id4>”} \
        ]}'

```


With this route you can add contacts of a user.

(see http://jsonapi.org/format/#crud-updating-to-many-relationships)

### HTTP Request

`POST /users/{id}/relationships/contacts`


|parameter|description |
|---------|------------------|
|id |the ID of the user|


### URL parameters

no URL parameters

### Authorization

Each user can set their own contacts.

Delete a user's contacts
-------------------------------

```
curl --request DELETE \
    --url https://example.com/users/<ID>/relationships/contacts \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \
    --header “Content-Type: application/vnd.api+json” \
    --data '{“data”: [ \
        {“type”: “users”, “id”:“<id1>”}, \
        {“type”: “users”, “id”:“<id4>”} \
        ]}'

```


This route can be used to delete a user's contacts.

(see http://jsonapi.org/format/#crud-updating-to-many-relationships)

### HTTP Request

`DELETE /users/{id}/relationships/contacts`


|parameter|description |
|---------|------------------|
|id |the ID of the user|


### URL parameters

no URL parameters

### Authorization

Each user can delete their own contacts.

Messages
-----------

Schema “messages”
-----------------

The components of a message are the same as those of a typical email.

### Attributes


|Attribute|Description |
|--------|--------------------------------|
|subject |The subject of a message |
|message |The content of a message |
|mkdate |Creation date of a message|
|priority|Type of relevance |
|tags |topics of the message |


### Relations


|relationship |description |
|----------|--------------------------|
|sender |sending user |
|recipients|recipients of a message|


All inbox messages
----------------------

Returns all messages of a user.

### HTTP Request

`GET /users/{id}/inbox`

#### Parameters


|Parameters|Description
|---------|--------------|
|id |ID of the user|


#### URL parameters


|Parameters |Description |
|--------------|------------------------------------------------------|
|filter[unread]|Should only unread messages be delivered?


If “filter\[unread\]” is not set, all messages are delivered. With “filter\[unread\]=1”, only unread messages are returned.

### Authorization

This route can only be used by the owner of the messages in question.

```
   curl --request GET \
       --url https://example.com/blubber-postings/<posting-id>/users/<user-id>/inbox \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


All outbox messages
-----------------------

Returns all outbox messages of a user

### HTTP Request

`GET /users/{id}/outbox`

### Parameter


|parameter|description |
|---------|--------------|
|id |ID of the user|


### Authorization

This route can only be used by the owner of the relevant messages.

```
   curl --request GET \
       --url https://example.com/blubber-postings/<posting-id>/users/<user-id>/outbox \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


Send a message
---------------------

### HTTP Request

`POST /messages`

### Authorization

This route can be used by any Studip user.

### Parameters

This route does not require any parameters

```
   curl --request POST \
       --url https://example.com/messages \
       --header “Content-Type: application/vnd.api+json” \
       --header “Authorization: Basic `echo -ne ‘root@studip:testing’ | base64`” \
       --data
       '{“data”: {“type”: “messages”, “attributes”: {“subject”: “A new email”, “message”: “This is my first email - super easy thanks to the API.”, “priority”: “normal” }, “relationships”: {“recipients”: {“data”: [{“type”: “users”, “id”: “6235c46eb9e962866ebdceeceece739ace5”}]}}}}'

```


View a message
----------------------

### HTTP Request

`GET /messages/{id}`


|parameter|description |
|---------|----------------|
|id |ID of the message|


### Authorization

This route can be used by owners of the respective message.

```
   curl --request GET \
       --url https://example.com/blubber-postings/messages/<message-id>/ \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


Delete a message
-----------------------

Deletes a message

### HTTP Request

`DELETE /messages/{id}`

### Authorization

This route can be used by owners of the respective message.

```
    curl --request DELETE \
    --url https://example.com/messages/<messages-id> \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \

```


Planner
------

This category includes everything that has to do with the timetable or calendar. The timetable is a semester-based weekly schedule that contains recurring weekly appointments that have either been entered by the user or have been entered due to events attended.

Schemes
--------

### Schema “calendar-events”

Resources of this type are events entered in the calendar by the user.

#### Attributes


|Attribute |Description |
|-----------|-----------------------------------------------|
|title |the title of the entry |
|description|the description of the entry |
|start |the start of the entry (ISO 8601) |
|end |the end of the entry (ISO 8601) |
|categories |the category of the entry (as a string) |
|location |the location of the entry |
|mkdate |the creation date of the entry |
|chdate |the date of the last change to the entry |
|recurrence |information about repetitions of the entry|


#### Relations


|Relation|Description |
|--------|----------------------------------------|
|owner |the user who created the entry|


### Schema “course-events”

Resources of this type represent one-off dates of registered courses.

#### Attributes


|Attribute |Description |
|-----------|-----------------------------------------------|
|title |the title of the entry |
|description|the description of the entry |
|start |the start of the entry (ISO 8601) |
|end |the end of the entry (ISO 8601) |
|categories |the category of the entry (as a string) |
|location |the location of the entry |
|mkdate |the creation date of the entry |
|chdate |the date of the last change to the entry |
|recurrence |information about repetitions of the entry|


#### Relations


|Relation|Description |
|--------|---------------------------------------------|
|owner |the event to which the entry belongs|


### Schema “schedule-entries”

Resources of this type represent entries in the timetable that a user has entered themselves.

#### Attributes


|Attribute |Description |
|-----------|----------------------------------------------|
|title |the title of the entry |
|description|the description of the entry |
|start |the time of the start of the entry (“hh:mm”)|
|end |the time of the end of the entry (“hh:mm”) |
|weekday |the day of the week of the entry (0-6) |
|color |the color of the entry (“#rrggbb”) |


#### relations


|Relation|Description |
|--------|----------------------------------------|
|owner |the user who created the entry|


### Schema “seminar-cycle-dates”

Resources of this type represent entries in the timetable that are made up of the regular dates of a course.

#### Attributes


|Attribute |Description |
|-----------|-----------------------------------------------|
|title |the title of the entry |
|description|the description of the entry |
|start |the time of the start of the entry (“hh:mm”) |
|end |the time of the end of the entry (“hh:mm”) |
|weekday |the day of the week of the entry (0-6) |
|recurrence |information about recurrences of the entry|
|locations |all locations where this entry takes place |


#### Relations


|Relation|Description |
|--------|---------------------------------------------|
|owner |the event to which the entry belongs|


Read all calendar entries
-------------------------------

```
curl --request GET \
    --url https://example.com/users/<ID>/events \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


This route can be used to query the user's calendar. Without further parameters, all entries for the next two weeks are returned.

### HTTP request

`GET /users/{id}/events`


|parameter|description |
|---------|------------------|
|id |the ID of the user|


### URL parameters



* Parameter: filter[timestamp]
  * Description: Start time of the calendar entries supplied (in seconds since 01/01/1970)


If “filter\[timestamp\]” is not set, all calendar entries for the next two weeks are returned.

This start time can be changed using “filter\[timestamp\]”. However, calendar entries for the next two weeks are always delivered.

### Authorization

Each user may use this route for themselves. Other users only have access to their own calendars.

All calendar entries (iCalendar)
----------------------------------

```
curl --request GET \
    --url https://example.com/users/<ID>/events.ics \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


This route can be used to query the user's calendar. The data is delivered in iCalendar data format. All** calendar entries are returned.

### HTTP request

`GET /users/{id}/events.ics`


|parameter|description |
|---------|------------------|
|id |the ID of the user|


### URL parameters

no URL parameters

### Authorization

Each user may use this route for themselves. Other users only have access to their own calendars.

All dates of an event
--------------------------------

```
curl --request GET \
    --url https://example.com/courses/<ID>/events \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


With this route all dates of an event can be queried.

### HTTP Request

`GET /courses/{id}/events`


|parameter|description |
|---------|------------------------|
|id |the ID of the event|


### URL parameter


|parameter |default|description |
|------------|-------|------------------------------|
|page[offset]|0 |the offset (see pagination)|
|page[limit] |30 |the limit (see pagination) |


### Authorization

The dates of an event are visible to all participants.

Read out timetable
--------------------

```
curl --request GET \
    --url https://example.com/users/<ID>/schedule \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


You can use this route to query your timetable. If no filter parameter is specified, the timetable for the current semester is delivered.

### HTTP Request

`GET /users/{id}/schedule`


|parameter|description |
|---------|------------------|
|id |the ID of the user|


### URL parameters



* Parameter: filter[timestamp]
  * Default: Start of the current semester
  * Description: Start time of the desired semester (in seconds since 01.01.1970)


### Authorization

Only your own timetable can be read.

Own timetable entries
---------------------------

```
curl --request GET \
    --url https://example.com/schedule-entries/<ID> \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


With this route you can read a single, self-written entry in the timetable.

### HTTP Request

`GET /schedule-entries/{id}`


|parameter|description |
|---------|-------------------|
|id |the ID of the entry|


### URL parameters

no URL parameters

### Authorization

Only the user who created the entry may read the entry.

Read out regular event dates
--------------------------------------------

```
curl --request GET \
    --url https://example.com/seminar-cycle-dates/<ID> \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


Description

### HTTP Request

`GET /seminar-cycle-dates/{id}`


|parameter|description |
|---------|------------------|
|id |the ID of the event|


### URL parameters

no URL parameters

### Authorization

All participants of an event can see the event.

Room/building
---------------

This category contains everything to do with resource management.

Schema “resources-objects”
--------------------------

All resource objects of resource management are represented with this schema.

### Attributes


|Attribute |Description |
|---------------|-----------------------------------------------------------|
|name |the name of the resource |
|description |the description of the resource |
|is-room |Is this resource a room?        |
|multiple-assign|Can this resource be assigned multiple times at the same time?    |
|requestable |Can a room request be made for this resource?     |
|lockable |Is this resource affected by a global blocking period?
|mkdate |Creation date |
|chdate |modification date |


### Relations


|Relation|Description |
|--------|-----------------------|
|category|Category of the resource|


Schema “resources-categories”
-----------------------------

This schema describes resource types.

### Attributes


|attribute |description |
|-----------|---------------------------------------------|
|name |the name of the type |
|description|the description of the type |
|system | |
|is-room |is this species a room?
|icon |number of the icon to be used |


### relations

no relations

Schema “resources-assign-events”
--------------------------------

All resource assignments are mapped with this schema.

### Attributes



* Attribute: repeat-mode
  * Description: at what interval and frequency is this resource assignment executed
* Attribute: start
  * Description: the date of the start of the allocation
* Attribute: end
  * Description: the date of the end of the allocation
* Attribute: owner-free-text
  * Description: Free text entry for the owner of this assignment


### Relations


|Relation |Description |
|----------------|------------------------------------|
|owner |(optional) the owner of the assignment|
|resources-object|the assigned resource |


All resources
---------------

```
curl --request GET \
    --url https://example.com/resources-objects \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


This route returns all resource objects.

### HTTP Request

`GET /resources-objects`

### URL parameters

no URL parameters

### Authorization

Every logged-in user can see the list of resource objects.

All assignments of a resource
-------------------------------

```
curl --request GET \
    --url https://example.com/resources-objects/<ID>/assignments \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


This route can be used to query the assignments of a resource.

### HTTP Request

`GET /resources-objects/{id}/assignments`


|parameter|description |
|---------|----------------------------|
|id |the ID of the resource object|


### URL parameters



* Parameter: filter[start]
  * Default: (today)
  * Description: optional; time (in seconds since 1.1.1970) from which the occupancy should be displayed
* Parameter: filter[end]
  * Default: (tomorrow)
  * Description: optional; time (in seconds since 1.1.1970) up to which the occupancy should be displayed


The parameters “filter\[start\]” and “filter\[end\]” must be specified as integers (seconds since 1.1.1970 00:00:00 UTC). If they are not specified, the occupancy of the current day is displayed.

### Authorization

Every logged-in user can see the list of resource allocations.

Semester
--------

Semesters indicate a specific study period in Stud.IP. They also serve as filters for courses and searches.

Schema “semesters”
------------------

In addition to the title and description, semesters contain metadata about the start and end time of the semester

### Attributes


|Attribute |Description |
|-----------|----------------------------|
|title |name of the semester |
|description|Further information on the semester|
|start |start time |
|end |end time |


### Relations

None

All semesters
-------------

GET /semesters

```
   curl --request GET \
       --url https://example.com/semesters \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \

```


One semester
------------

GET /semesters/{id}

```
   curl --request GET \
       --url https://example.com/semesters/<semester-id> \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \

```


events
---------------

Schema “courses”
----------------

### Attributes


|Attribute |Description |
|-------------|--------------------------------------|
|course-number|ID of the course |
|title |Title of the course |
|subtitle |subtitle of the course |
|course-type |type of the course (seminar, lecture...)|
|description |description of the course |
|location |location of the course |
|miscellaneous|other |


### Relations


|relationship |description |
|----------------|--------------------------------------------------|
|institute |The assigned institution |
|start-semester |start-semester of the course |
|end-semester |End-semester of the course |
|files |Reference to files within the course |
|documents |Reference to documents within the course|
|document-folders|Folders for files within the course |


Schema “course-memberships”
---------------------------

Indicates participation in a course with your role.

### Attributes



* Attribute: permission
  * Description: Role of the user (author, lecturer, etc...)
* Attribute: position
  * Description: Position in the participant list
* Attribute: group
  * Description: Order in the participant list
* Attribute: mkdate
  * Description: Creation date
* Attribute: label
  * Description: the “function” of the participant (see web interface)
* Attribute: notification
  * Description: Will I receive an e-mail notification once a day about new content in this event?
* Attribute: comment
  * Description: Participant comment for lecturers
* Attribute: visible
  * Description: Visibility in the course


The “visible” field is only visible to you or the lecturers of the course.

### Relationships


|Relation|Description |
|--------|-------------------------------------|
|course |The course for the participants|
|user |User of the event |


### URL parameters


|Parameter |Default|Description |
|----------------|-------|---------------------------------------|
|page[offset] |0 |the offset (see pagination) |
|page[limit] |30 |the limit (see pagination) |
|filter[q] |- |a search term (at least 3 characters) |
|filter[fields] |all |which fields to search in |
|filter[semester]|all |in which semester to search|


The parameter “filter\[fields\]” can have the following values: 'all', 'title\_lecturer\_number', 'title', 'sub\_title', 'lecturer', 'number', 'comment', 'scope'.

All events
--------------------

This route can be used to read all events.

### HTTP Request

`GET /courses`

### Parameters

This route does not require any parameters

### Authorization

Any logged in user can use this route.

### Parameters


|Parameters|Description |
|---------|-------------|
|id |ID of the course|


### Authorization

Every participant of the course can use this route.

```
curl --request GET \
    --url https://example.com/courses \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


An event
------------------

Returns an event.

### HTTP Request

`GET /courses/{id}`

### Parameter


|parameter|description |
|---------|-------------|
|id |ID of the course|


### Authorization

Any participant in the course or root can use this route.

```
   curl --request GET \
       --url https://example.com/courses/<course-id> \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


All events of a user
----------------------------------

Returns all events of a user.

### HTTP Request

`GET /users/{id}/courses`

### Parameter


|parameter|description |
|---------|--------------|
|id |ID of the user|


### Authorization

Every logged in user can use this route.

```
   curl --request GET \
       --url https://example.com/users/<user-id>/courses \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


Participation in an event
------------------------------

Returns all courses with the respective participant status of a user.

### HTTP Request

`GET /courses/{id}/memberships`

### Parameter


|parameter|description |
|---------|-------------|
|id |ID of the course|


### Authorization

Users with at least admin status or participants of the course can use this route.

```
   curl --request GET \
       --url https://example.com/courses/<course-id>/memberships \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


IDs of the participations
------------------

Returns the references to the participants of a course.

### HTTP request

`GET /courses/{id}/relationships/memberships`

### Parameter


|parameter|description |
|---------|-------------|
|id |ID of the course|


### Authorization

Users with at least admin status or participants of the course can use this route.

```
   curl --request GET \
       --url https://example.com/courses/<course-id>/relationships/memberships \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


Read out a participation
-----------------------

```
   curl --request GET \
       --url https://example.com/course-memberships/<ID> \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


Returns a participation.

### HTTP Request

`GET /course-memberships/{id}`

### Parameter


|parameter|description |
|---------|----------------|
|id |ID of participation|


### Authorization

Only the participant himself can read the participation

Change a participation
----------------------

```
   curl --request PATCH \
       --url https://example.com/course-memberships/<ID> \
       --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \
       --header “Content-Type: application/vnd.api+json” \
       --data '{“data”: {
           “type”: “course-memberships”,
           “id”: “<ID>”,
           “attributes”: {“group”:2, “visible”: “no”}
       }}'

```


This route can be used to change the attributes of participation in an event.

### HTTP request

`PATCH /course-memberships/{id}`

### Parameter


|Parameter|Description |
|---------|----------------|
|id |ID of participation|


### Authorization

Only the participant himself can change the participation.

Wiki
----

Schema “wiki-pages”
-------------------

In addition to the content and name, each wiki page contains metadata on the current version.

### Attributes


|Attribute|Description |
|--------|-------------------------------|
|keyword |The name of the wiki page |
|content |The content of the wiki page |
|chdate |The date of the last change|
|version |The current version number |


### Relations


|relationship|description |
|--------|-----------------------------------------------------|
|author |The author of the wiki page |
|range |The range of a wiki page is the corresponding course|


Wiki pages of a course
------------------------

`GET /courses/{id}/wiki-pages`

### Parameters


|Parameter|Description |
|---------|-----------------|
|id |The ID of the course|


```
  curl --request GET \
      --url https://example.com/courses/<COURSE-ID>/wiki-pages \
      --header “Content-Type: application/vnd.api+json” \
      --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \

```


### Authorization

The user should be a member of the corresponding course.

> The request returns JSON similar to this:

```
{
  “meta”: {
    “page”: {
      “offset”: 0,
      “limit”: 30,
      “total”: 2
    }
  },
  “links”: {
    “first”: “/?page[offset]=0&page[limit]=30”,
    “last”: “/?page[offset]=0&page[limit]=30”
  },
  “data”: [
    {
      “type”: “wiki-pages”,
      “id”: “a07535cf2f8a72df33c12ddfa4b53dde_ulyq”,
      “attributes”: {
        “keyword”: “ulyq”,
        “content”: “There are in this team at the moment, oh, some players forget their pro what they are. I don't read a lot of newspapers, but I've seen a lot of situations. First of all, we didn't play offense.",
        “chdate”: “2019-04-23T12:10:26+02:00”,
        “version”: 1
      },
      “relationships”: {
        “author”: {
          “data”: {
            “type”: “users”,
            “id”: “e7a0a84b161f3e8c09b4a0a2e8a58147”
          },
          “links”: {
            “related”: “jsonapi.php/v1/users/e7a0a84b161f3e8c09b4a0a2e8a58147”
          }
        },
        “range”: {
          “data”: {
            “type”: “courses”,
            “id”: “a07535cf2f8a72df33c12ddfa4b53dde”
          },
          “links”: {
            “related”: “jsonapi.php/v1/courses/a07535cf2f8a72df33c12ddfa4b53dde”
          }
        }
      }
    },
    {
      “type”: “wiki-pages”,
      “id”: “a07535cf2f8a72df33c12ddfa4b53dde_yxilo”,
      “attributes”: {
        “keyword”: “yxilo”,
        “content”: “There are in this team at the moment, oh, some players forget their pro what they are. I don't read a lot of newspapers, but I've seen a lot of situations. First of all, we didn't play offense.",
        “chdate”: “2019-04-23T12:10:26+02:00”,
        “version”: 1
      },
      “relationships”: {
        “author”: {
          “data”: {
            “type”: “users”,
            “id”: “e7a0a84b161f3e8c09b4a0a2e8a58147”
          },
          “links”: {
            “related”: “jsonapi.php/v1/users/e7a0a84b161f3e8c09b4a0a2e8a58147”
          }
        },
        “range”: {
          “data”: {
            “type”: “courses”,
            “id”: “a07535cf2f8a72df33c12ddfa4b53dde”
          },
          “links”: {
            “related”: “jsonapi.php/v1/courses/a07535cf2f8a72df33c12ddfa4b53dde”
          }
        }
      }
    },
    “[...]”
  ]
}

```


Wiki page
----------

Returns a wiki page.

`GET /wiki-pages/{id}`


|parameter|description |
|---------|---------------------|
|id |The ID of the wiki page|


```
  curl --request GET \
      --url https://example.com/wiki-pages/<ID> \
      --header “Content-Type: application/vnd.api+json” \
      --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \
      --data

```


### Authorization

The user should be a member of the corresponding course.

> The request returns JSON similar to this:

```
{
  “data”: {
    “type”: “wiki”,
    “id”: “48101a5a47c34f80999cc01266b32536_tastyTest”,
    “attributes”: {
      “keyword”: “tastyTest”,
      “content”: “This is dsdsadsad”,
      “chdate”: “2018-06-05T14:12:29+02:00”,
      “version”: 1
    },
    “relationships”: {
      “author”: {
        “data”: {
          “type”: “users”,
          “id”: “76ed43ef286fb55cf9e41beadb484a9f”
        },
        “links”: {
          “related”: “/stud35/plugins.php/argonautsplugin/users/76ed43ef286fb55cf9e41beadb484a9f”
        }
      },
      “range”: {
        “data”: {
          “type”: “courses”,
          “id”: “48101a5a47c34f80999cc01266b32536”
        },
        “links”: {
          “related”: “/stud35/plugins.php/argonautsplugin/courses/48101a5a47c34f80999cc01266b32536”
        }
      }
    },
    “links”: {
      “self”: “/stud35/plugins.php/argonautsplugin/courses/48101a5a47c34f80999cc01266b32536/wiki/tastyTest”
    }
  }
}

```


Create wiki page
------------------

Creates a wiki page.

`POST /courses/{id}/wiki-pages`


|parameter|description |
|---------|------------------------|
|id |The ID of the course|


```
  curl --request POST \
      --url https://example.com/courses/<COURSE-ID>/wiki \
      --header “Content-Type: application/vnd.api+json” \
      --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \
      --data
      '{“data”: {“type”: “wiki-pages”, “attributes”: {“keyword”: “testing”, “content”: “wiki created”}}}'

```


### Authorization

The user should be a member of the corresponding course.

Change wiki page
------------------

Updates a wiki page.

`PATCH /wiki-pages/{id}`


|Parameters|Description |
|---------|---------------------|
|id |The ID of the wiki page|


curl --request PATCH \\ --url https://example.com/wiki-pages/ \\ --header “Content-Type: application/vnd.api+json” \\ --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`” \\ --data '{“data”: {“type”: “wiki-pages”, “attributes”: {“content”: “wiki changed”}}}' \`\`\`

### Authorization

The user should be a member of the corresponding course.

Pagination
-----------

Many results from GET routes are returned paginated. The entirety of all results is distributed over several pages and only a section is returned in each case. This section can be influenced by the following URL parameters


|Page-Parameter|Description |
|--------------|----------------------|
|page[offset] |the pagination offset|
|page[limit] |the pagination limit |


The 'page' parameter is used according to the JSON:API specification.

Error
------

The Stud.IP JSON:API uses the error codes that are also used in the [JSON API specification](https://web.archive.org/web/20200919174830/http://jsonapi.org/format).



* Error code: 401
  * Meaning: Unauthorized - You do not have the required authorization.
* Error code: 403
  * Meaning: Forbidden - The desired operation is not available.
* Error code: 404
  * Meaning: Not Found - The desired resource or relation could not be found.
* Error code: 409
  * Meaning: Conflict - When creating or changing resources or relations, restrictions in Stud.IP are violated. Example: A resource of the wrong type is to be added to a relation.
* Error code: 500
  * Meaning: Internal Server Error - There is a problem on the server. Try again later!


Discovery
---------

Even though JSON:APIs are inherently much more discoverable than conventional REST APIs, it doesn't hurt to offer a special route to display all available routes.

Schemas
--------

### Schema “slim-routes”

Resources of the type “slim-routes” represent the active routes of the Stud.IP-JSON:API.

### Attributes


|Attribute|Description |
|--------|----------------------------------------------------------|
|methods |a vector of HTTP verbs such as GET, POST, PATCH and DELETE|
|pattern |a URI pattern such as “/file-refs/{id}” |


### relations

no relations available

Show all routes
--------------------

```
curl --request GET \
    --url https://example.com/discovery \
    --header “Authorization: Basic `echo -ne ‘test_author:testing’ | base64`”

```


With this route you get a list of all active routes of the Stud.IP-JSON:API.

### HTTP Request

`GET /discovery`

### URL parameters

no URL parameters

### Authorization

Every logged in user may access this route.

Stud.IP system
--------------

All routes that have to do with the Stud.IP system itself are collected in this category.

Schemes
--------

### Schema “studip-properties”

Selected configuration settings and features of the Stud.IP installation are mapped with this schema.

### ID

The ID of the setting is not an MD5 hash but a fixed abbreviation for a setting/feature.

### Attributes


|Attribute |Description |
|-----------|----------------------------------------------|
|description|a description of the setting/feature|
|value |the value of the setting/feature |


### relations

No relations available

Read all Stud.IP properties
--------------------------------

```
curl --request GET \
    --url https://example.com/studip/properties \
    --header “Authorization: Basic `echo -ne ‘test_autor:testing’ | base64`”

```


Returns all Stud.IP settings/characteristics

### HTTP Request

`GET /studip/properties`

### URL parameters

no URL parameters

### Authorization

Every logged-in user may access this route.