$user_info, 'is_activated', $_SESSION['mc'] - mod cache - are widely used variables. For more details, please refer to the code documentation. This is a quick list that may come in handy.

=='is_activated'==

* __0__ - waiting for email activation
* __1__ - activated
* __2__ - waiting email activation after email change
* __3__ - waiting for admin approval
* __4__ - waiting for deletion
* __5__ - pending COPPA
+10 for banned users

== $user_info['mod_cache'] and $_SESSION['mc'] ==
* __time__ - the last time (timestamp) the mod_cache array has been rebuilt;
* __id__ - the user id;
* __gq__ - __g__roup __q__uery, contains a pre-made query for groups the user is moderator of, it can be:
 * 0=1 - moderator of no groups;
 * 1=1 - allowedTo('manage_membergroups');
 * id_group IN ({list_of_groups}) - list_of_groups is a list (comma separated) of groups the user is moderator of;
* __bq__ - __b__oards __q__uery, contains a pre-made query of boards the user has moderation powers, it can be:
 * 0=1 - moderator of no boards;
 * 1=1 - allowedTo('moderate_forum');
 * id_board IN ({list_of_boards}) - list_of_boards is a list (comma separated) of boards the user has moderation powers;
* __ap__ - __a__pprove __p__osts, an array of boards the user can approve posts in, in other words the return of boardsAllowedTo('approve_posts');
* __mb__ - __m__oderator __b__oards, an array of boards the user is moderator of;
* __mq__ - __m__oderator __q__uery, a pre-made query of boards the user is moderator of, it can be:
 * 0=1 - moderator of no boards;
 * 1=1 - allowedTo('moderate_forum');
 * b.id_board IN ({list_of_boards}) - list_of_boards is a list (comma separated) of boards the user is moderator of.
