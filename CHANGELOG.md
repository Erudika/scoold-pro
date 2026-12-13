## `1.71.0` - 2026-12-13
- fixed performance of data exports from Admin page
- fixed Velocity strict math deprecation warning
- fixed permissions checks for operations (edit, close, merge, approve, restore, deprecate, delete) on questions an answers
- fixed email sending batches broken when a single email gets rejected
- fixed import endpoint lacking security checks and zip bomb mitigation
- fixed voting does not check user's space membership status
- removed Scoold traffic data from search index

## `1.70.5` - 2026-11-22
- fixed security issue with admin recongition method matching lowercase admin identifiers

## `1.70.4` - 2026-11-20
- added tests for HTML in Velocity variables
- fixed invalid query syntax in SearchUtils
- fixed security issue in onboarding controller
- reverted previous change in ScooldServer regarding HTML escaping in Velocity templates
- added KaTeX options to support inline formulas $..$
- added native image build argument to decrease binary size

## `1.70.3` - 2026-11-14
- added deny list for onboarding test connection endpoints
- added missing check to onboarding connection endpoints
- added space label breadcrumbs on tags page
- added H1 tags in templates
- fixed escaping of user-supplied tags in space queries
- added canonical meta tag in base.vm
- fixed security issues around onboarding
- fixed deprecated Velocity escape config
- fixed bug in relation to GHSA-2c7q-vr7m-jhfv
- fixed incorrect visual feedback presented when the connection to backend is lost
- fixed signin.vm template
- restored the use of forward headers in prod
- updated reachability-metadata.json
- updated dependencies

## `1.70.2` - 2026-09-21
- fixed duplicate IDs error on batch updating unapproved answers
- updated Para client
- updated dependencies
- fixed thread blocking when Scoold is trying to connect to Para, for single-threaded environmets like Lambda
- fixed UI bug when personal API key is revoked and the validity dropdown remains hidden
- added new option scoold.voting_on_homepage_enabled to enable/disable the vote buttons on questions shown on the homepage

## `1.70.1` - 2026-08-27
- updated dependencies
- fixed minor issue in SettingsController with fav tags not being trimmed properly on save
- fixed regular users able to approve and delete any report if ID is known
- fixed regular users able to read any comment if ID is known via /questions/{id}?commentid= query parameter
- fixed users with personal tokens able to delete any webhook if ID is known, via API
- fixed users with personal tokens able to view comments for unapproved posts via API
- fixed any user able to view unapproved posts' body and title from the revisions page, incl. via API
- fixed users with personal tokens able to view all spaces an admin/mod is member of, via API
- fixed users with personal tokens able to create webhooks freely via API
- fixed users with personal tokens able read similar posts via API, without proper space filtering
- fixed users with personal tokens able read all posts from other people's profiles via API, without proper space filtering
- fixed users with personal tokens able to add themselves to any space via API
- fixed  space visibility for users with personal tokens via API
- fixed personal token validity not displayed correctly
- fixed user data exposure when API is called personal access tokens
- fixed feedback posts cannot be deleted bug
- fixed ScooldConfig objects storing not calling the overriding method .store()
- fixed color contrast in CSS for admin dashboard when using dark mode

## `1.70.0` - 2026-08-13
- added security events for almost all actions in Scoold and tied them into the new audit log feature
- fixed issues with top contributors leaderboard
- refactored and added traffic tracking methods in `DashboardService` class
- updated lang_en.properties and fix minor issue with onboarding check
- added 3rd-party license notices in `/admin/environment`
- added new feature - admin dashboard
- fixed profile link macro for anon users
- fixed invalid query bug in `SearchUtils` when visiting the people page, fixed NPE in `ScooldUtils`
- updated dependencies
- added theme preview screenshots
- refactored search query helper methods and moved them to `SearchUtils`
- refactored search queries to return better results, changed default sorting to score-based instead of timestamp-based
- fixed API returning inconsistent results due to missing space ID, when calling `GET /api/tags/{tag}/questions` endpont
- added checkbox to enable temporary anonymous posting of content
- added IP-based filtering for visitors trying to post anonymously, closes Erudika/scoold#479
- fixed NPE in `Profile` class when posting anonymously
- fixed bug in search query with spaces throwing invalid URL exception for canonical URLs

## `1.69.3` - 2026-07-09
- added personal token validity period selection box on settings page
- minor fix in config docs
- fixed bug in personal token validity period having the wrong time unit
- fixed API endpoints for getComment() and getReport() missing additional permissions checks
- fixed sensitive info filter for config values in MCP responses
- added admin checks in config-related MCP tools
- fixed bug with incorrect values in config editor on Admin page
- fixed incorrect data type in ScooldConfig doc annotation

## `1.69.2` - 2026-06-30
- merged PR: add tests for avatar repository and generator classes
- fixed NPE in `ScooldUtils` breaking API auth

## `1.69.1` - 2026-06-25
- refactored api token checks to allow short-lived service tokens to access /api/stats
- updated emailer class to fix an issue with the TO: field
- fixed deprecation warnings
- minor CSS fix
- fixed config editing and exposure through the API should be limited and disabled if `scoold.config_editing_enabled = false`
- fixed CORS configuration allowing any origin too broadly
- fixed open redirect issue in `HttpUtils`

## `1.69.0` - 2026-06-12
- updated Spring Boot to 4.1.0 and some other dependencies
- fixed bug in `saveConfig()` method in `AdminController`
- added flag to force onboarding screen to appear
- updated `reachability-metadata.json`
- fixed onboarding issues
- fixed space membership checks in several places (security hardening)
- fixed comment rendering in MS Teams integration
- fixed method override in `Emailer` class
- fixed comment styling when containing embedded images
- updated all localization files with new strings
- added new option `scoold.presigned_uploads_ttl_sec` to set the TTL for presigned links to uploaded files
- fixed Teams notification card and error message
- fixed MS Teams integration embedded images, dialogs, etc.
- updated Para client
- added support for embedded hashtags in post body when creating questions from 1:1 chat with Scoold bot in Teams/MM/Slack
- added support for presigned file links to uploaded files, to be viewed inside Teams/MM/Slack channels
- fixed MS Teams channel not notified on answer created from 1:1 chat with bot
- added fix to MS Teams integration dialog boxes not showing up
- added MS Teams bot tenant id
- added mailer settings for Para client applications
- added new onboarding wizard when Scoold is initally started with no configuration or data
- added service URL caching in Teams integration
- fixed teams and channels listing on Admin page for MS Teams integration
- fix for issue with email notification not being sent for new questions
- minor fix for icon sizes on the signin page
- minor fix when doing parallel stream processing
- fixed listing teams channels on the Admin page and a NPE in `TeamsUtils`
- fixed comments CSS

## `1.68.2` - 2026-05-27
- added option to enable/disable rate limited posting - `scoold.rate_limited_posting_enabled = true`
- fixed regression - answers not posting

## `1.68.1` - 2026-05-26
- refactored the handling of the new question form to prevent content duplication
- refactoring of the Emailer class
- fixed mention notifications should be skipped early if no mentions present in post content
- fixed various issues with mentions, emailer, comments, search query sanitization
- improved upload speed for S3 and Azure Blobs
- improved export task with option to store it using storage service
- implemented presigned links with SAS tokens in the Azure blob storage service
- minor fix - revision not available in native image

## `1.68.0` - 2026-05-20
- updated easyMDE editor
- updated emojis
- fixed icon font size in CSS
- added cities.json file
- fixed broken links to user profile page when rendering comments
- fixed NPE when verifying API tokens without an expiration time
- fixed NPE in ScooldRequestInterceptor
- minor fix for invalid API key errors on Admin page
- fixed issues with native image
- added new option to enable SAML attributes delegation to Scoold, added support for spaces and groups assignment from SAML attributes
- added new option to enable LDAP attributes delegation to Scoold, added support for space assignment from LDAP attributes
- fixed new badge notifications not showing for users returning to the site after some time
- added Croatian and Czech translations
- added simplified periodic summary email execution for restricted single-threaded environments
- added button on profile page to allow admins to stop all email notifications for a user
- added new API endpoints for managing user notification subscriptions, fixed notification settings not persisting bug, and other minor bugs
- added rate-limiting for questions and answers to prevent post duplication and spam
- added caching for static resources
- minor fix in footer
- fixed A11Y issues, colors and contrast, fixed UI issues in dark mode
- fixed bug in UI configuration manager on Admin page
- removed all use of FontAwesome, replaced with inline SVGs, removed external font Roboto, huge cleanup and many UI fixes
- testing with embedded SVGs
- updated dependencies
- minor fix - added defer to scripts in footer
- updated PrismJS
- greatly improved Markdown preview rendering in editor
- migrated from MathJax to Katex, updated PrismJS highlighter
- updated reachability-metadata.json
- minor cleanup in footer scripts
- added Mermaid support in Markdown
- completely refactored Teams integration and fixed various issues in the Slack and Mattermost integrations
- fixed revisions handling and the missing original revision bug, after importing an SO archive
- fixed latency incurred when calling the sync spaces method on every request, when Teams/Slack/MM integrations are enabled
- reverted back to sync HTTP client in Slack integration

## `1.67.1` - 2026-04-29
- fixed broken default descending sort order
- updated import code
- fixed minor issue in AdminController
- improved import task speed
- updated dependencies
- updated reachability-metadata.json and Para Client
- added ParaClient's async methods where we have slow operations
- refactoring async Slack notification methods to use the async HTTP client, instead of Para.asyncExecute()
- fixed issues with the import from SO feature
- added workaround for the file upload limitiation when restoring large archives
- added Catalan and Albanian translations
- added support for service tokens used by Scoold Cloud for health checks

## `1.67.0` - 2026-04-20
- **added MCP server implementation based on Spring AI**
- **added new feature - personal access tokens for the Scoold API and MCP server**
- added security checks in `ApiController` for better handling of personal access tokens
- updated `reachability-metadata.json`
- added personal token expiration configuration property
- minor fix for wrong default space name in `Post` class
- minor fix for null content body in comments and posts
- minor fix for invalid addition to an empty list in `ApiController`
- minor fix for occasionally incorrect appid value shown in API responses
- fixed bug where reports count badge is not updated instantly when reports are deleted
- added optional override entity map in `ApiController` creation methods
- added explicit Pager request parameters in `ApiController`

## `1.66.2` - 2026-04-06
- refactoring - declared explicit request parameters in `ApiController` methods
- fixed unsafe handling of postId when creating new questions in `QuestionsController.post()`
- added missing filter on questions page for listing questions with accepted answer
- removed local MathJax script in favor of the up-to-date CDN-hosted scripts

## `1.66.1` - 2026-03-31
- fixed feedback ownership not verified on delete
- fixed location box duplication when editing questions
- fixed checkbox rendering in Markdown
- added JSON-LD metadata for questions, answers and profiles
- fixed sitemap should be disabled for private sites
- fixed webmanifest images and config, added new favicons
- updated Para client
- fixed styling on task lists in Markdown and the padding on the location input field, under the markdown editor
- updated dependencies
- fixed NPE on Admin page when rendering overloaded config

## `1.66.0` - 2026-01-26
- updated Para client and Spring Boot to 4.0.2
- fixed bug causing exception when a file with non-ascii chars in the name is downloaded
- fixed bug which caused broken links for all uploaded files when the server's host_url or context_path has changed
- minor CSS fix for comment images showing up too big
- fixed upload links should be relative and not contain the host url
- updated `reachability-metadata.json`
- fixed S3 config loading settings
- fixed optimization of multiple requests sent to Para, increasing UI load times
- fixed app settings API called twice in a row for no reason
- fixed `service-worker.js` duplicate requests to server by disabling preloads
- updated `reachability-metadata.json`
- removed calls to commons-io `IOUtils`
- added option to load config from S3 on startup
- updated native-image build configuration
- fixed native-image build
- fixed unused exception in `UploadController`
- added view query parameter to static files, added `cache-control` header
- changed native image output package name
- minor refactoring - removed `javax.inject` API, fixed issues with native image
- fixed current space selection ambiguity, by showing space name in navbar
- fixed settings form not triggering
- added SBOM plugin in `pom.xml`
- removed support for local SAML and LDAP authentication in favor of the centralized SAML/LDAP authenticaiton filters in Para
- upgraded Spring Boot to v4.0
- minor styling changes on the backups page
- reorganized layout on the settings page
- updated language file
- removed the use of Google Maps for the 'near me' feature, refactored location input autocomplete
- bump Java compatibility baseline to 21
- fixed og:url meta tag in base html template
- removed dependency on Akismet Kotlin client
- removed dependency on Azure SDK for blob storage
- updated dependencies
- removed AWS SDK dependency in favor of the lightweight Java client for AWS
- added `.dockerignore`
- updated `Dockerfile`
- updated `pom.xml` for native image
- minor CSS fix for profile boxes on the people page

## `1.65.0` - 2025-10-22
- added new config option `scoold.security.ldap.displayname_attribute` for mapping the LDAP display name to the user's full name
- updated dependencies
- migrated code to use new `StringUtils` namespaces, fixed deprecation warnings
- added profile link sharing button
- added new config option `scoold.ai_training_allowed` for permission for AI training on content from the website, implementing the new RSL standard.
- fixed bug in post links leading to 404 errors, updated dependencies

## `1.64.5` - 2025-05-28
- updated Para client
- updated dependencies
- added support for property filters in Slack/Teams/Mattermost webhooks
- fixed unnecessary full page reload when saving each configuration change on Admin page
- fixed broken profile link when server is deployed under a specific context path

## `1.64.4` - 2025-04-04
- fixed bug which broke most API endpoints when Scoold is deployed under a context path
- increased default header size for client requests to prevent auth failures

## `1.64.3` - 2025-03-27
- updated Para client
- updated dependencies
- fixed another bug in Stack Overflow link rewriting code with missing file extensions
- fixed bug in Stack Overflow link rewriting code
- fixed Stack Overflow link rewriting pattern for imports from SO
- updated Spring Boot

## `1.64.2` - 2025-01-23
- updated Para client
- fixed bug in clientside JS when loading more results on page (MathJax not defined)
- fixed bug when importing single JSON file from an SO backup archive
- fixed issues with configuration API where config properties could not be cleared from config file
- fixed buggy redirect on login for SEO links containing accent chars in questions and profile links [merged #465]
- fixed configuration editing bug on Admin page which prevented changes to boolean config properties
- updated Spring Boot and Velocity dependencies

## `1.64.1` - 2024-12-15
- added new configuration options for enabling/disabling data import/export and configuration editing from the UI
- fixed UI bug when hovering over custom badges on profile page
- fixed profile link issues with # when user discoverability is disabled
- updated Spring Boot
- fixed logs returned by API are too long sometimes
- fixed Velocity exception in pagination.vm when page param doesn't contain digits

## `1.64.0` - 2024-10-29
- updated Para client
- added limit for number of returned log lines in API controller
- fixed redirects
- updated dependencies
- replaced zxing library with QR4J for QR code gen
- refactored config parsing methods
- fixed URI and paths normalization
- updated Spring Boot
- added support for setting a preffered starting space each user individually
- updated jQuery
- fixed bug with JS modals on AJAX load

## `1.63.0` - 2024-10-11
- fixed bug which prevented bulk-edit operations via API for a large number of users
- updated API controller to allow spaces parameter for /users/{id}/moderator requests
- fixed bug in previous commit
- fixed query filter for questions with no accepted answer, when applied through the filter drawer
- fixed mention links in MS Adaptive cards JSON and other issues around Teams integration
- fixed issues when using Scoold as native image and working with MS Teams
- fixed a few issues and bugs around the MS Teams integration
- added new configuration option to allow private teams listing for the Scoold <-> MS Teams integration
- fixed Teams integration errors when running Scoold as native image

## `1.63.0` - 2024-10-11
- fixed bug which prevented bulk-edit operations via API for a large number of users
- updated API controller to allow spaces parameter for /users/{id}/moderator requests
- fixed bug in previous commit
- fixed query filter for questions with no accepted answer, when applied through the filter drawer
- fixed mention links in MS Adaptive cards JSON and other issues around Teams integration
- fixed issues when using Scoold as native image and working with MS Teams
- fixed a few issues and bugs around the MS Teams integration
- added new configuration option to allow private teams listing for the Scoold <-> MS Teams integration
- fixed Teams integration errors when running Scoold as native image

## `1.63.0` - 2024-10-11
- fixed bug which prevented bulk-edit operations via API for a large number of users
- updated API controller to allow spaces parameter for /users/{id}/moderator requests
- fixed query filter for questions with no accepted answer, when applied through the filter drawer
- fixed mention links in MS Adaptive cards JSON and other issues around Teams integration
- fixed issues when using Scoold as native image and working with MS Teams
- fixed a few issues and bugs around the MS Teams integration
- added new configuration option to allow private teams listing for the Scoold <-> MS Teams integration
- fixed Teams integration errors when running Scoold as native image

## `1.62.0` - 2024-08-01
- fixed converting answer to comment doesn't update answercount on parent question
- updated API docs
- updated dependencies
- fixed problematic space filter for moderators when browsing the default space
- added a couple of new webhook events - question.approve and answer.approve to trigger when a mod approves a post
- fixed login email should not be case-sensitive
- fixed JS for tooltips on tag descriptions
- fixed minor bug with Akismet integration
- added new API endpoint for listing answers for a particular question /api/posts/{id}/answers
- fixed tooltips for tag descriptions
- updated reflect-config
- added support for printing out logs throught the stats API endpoint
- fixed space caching issue when adding or removing spaces on Admin page
- fixed bug which caused reports to be left uncleared for posts that were already approved
- removed Rome dependency and upgraded RSS feed to 2.0

## `1.61.0` - 2024-06-07
- updated Para client
- fixed reputation overlay z-index
- fixed storage service loading in native image
- fixed broken image file uploads in native image
- added log message indicating which storage service is used
- added two-factor authentication implemented with TOTP codes
- added Akismet API integration and automatic spam protection
- fixed response content type for config endpoints in ApiController
- fixed clarity of space label in navbar when a space is selected
- added tag description on search by tag page
- fixed loading of external scripts from https
- improved UX for configuration forms on admin page
- reorganized and improved configuration panel on Admin page allowing for real-time config changes without restart
- added support for Webhook property filters
- fixed confusing error messages around changing email on profile page
- updated reflection config for native image
- fixed velocity for loop counter in native image
- minor fix for unknown version bug in API stats responses
- minor fix for filters questions page when a tag is also selected
- added tag descriptions on tag tooltips
- added option for fetching app version from ENV variable when running as native image
- added API support for uploading HOCON configuration directly
- added option for saving server configuration directly using a service token
- minor fix - approved domains should not be case sensitive
- added shading plugin for native image
- updated reflection config for native image
- removed unused fields in CoreUtils
- fixed various issues around the native build and added working native image configuration
- renamed reflection-config.json
- minor change - removed unnecessary call to ParaObjectUtils
- added support for searching users by email in the top search box

## `1.60.0` - 2024-04-27
- migrated project to Spring Boot 3.x
- updated Para client to 1.50
- added new reward for answer authors
- update API to support tag descriptions
- added support for tag descriptions
- native image build config
- updated deleteAll() methods
- fixed build with new version of Para Client
- fixed reports not deleted when question is deleted
- added space label for posts shown on the reports page
- added native image build profile
- added French translation strings
- updated Dockerfile to JDK 21 Temurin

## `1.58.1` - 2024-04-08
- updated Para client
- fixed bug in bulk edit spaces
- updated API docs
- updated API docs
- fixed new space missing in list of spaces if created by other admins, but reappears after restart

## `1.58.0` - 2024-03-18
- implemented Emailer method for sending messages with attachments
- minor fix for skipping repeated identical login requests
- added option to send host_url as an index appended to appid in the state parameter of an auth request
- fixed issues around reports after parent posts have been deleted, merged or approved; reports will be auto-deleted going forward
- added new option for auto approval of answers even if questions need approval
- fixed ambiguous filter for 'unapproved' questions and moved it to the filter drawer on the questions page
- fixed bad HTML syntax on reports page
- fixed rare invalid query error message when searching for users with AJAX requests and query contains symbols
- fixed bug which prevented default space template from loading on first visit to the ask question page
- minor fix - changed sort order of posts on profile page to be newest first
- minor fix - added default space to list of available notification filters on settings page
- minor fix - removed redundant email notification for new posts when post is approved

## `1.57.5` - 2024-02-20
- add new configuration option to enable Scoold to run on two or more different public host URLs

## `1.57.4` - 2024-02-06
- fixed email verification flow when changing email address on profile page
- fixed /api/ping endpoint should return error if server isn't healthy
- fixed missing users due to incorrect query string

## `1.57.3` - 2024-01-19
- updated dependencies
- fixed space dropdown position when asking new questions and not loading templates when changing space
- fixed user search bar on People page not working as expected for substrings of name
- fixed broken and inconsistent behavior when using Slack's edit and ask button on threaded messages
- fixed all cookies should be HttpOnly since JS code does not read any of them
- minor change of wording in docs

## `1.57.2` - 2023-12-06
- updated Para client to 1.49.1
- fixed bug preventing external scripts config from being loaded via ENV variable
- fixed visibility of unapproved questions and answers even if posts_need_approval is set to false
- added 3 new standard webhook events - question.view, user.signin, user.search
- fixed issues causing Slack integration to crash while exporting threads

## `1.57.1` - 2023-11-23
- improved exception handling during profile creation to prevent profile overwrites
- added additional check before creating a new profile to prevent overwriting of existing users
- added additional checks and logging when validating API keys
- fixed caching issue when adding/removing spaces on multiple hosts behind load balancer
- fixed issue which could cause API keys to be overwritten in DB if a new one is registered quickly after startup
- fixed bug which caused all users to be notified for questions with no tags

## `1.57.0` - 2023-10-25
- added support for updating basic user notification options and favorite tags via API
- fixed broken MathJax rendenring when a new page of data is loaded with AJAX
- added new moderation button to quickly convert an answer to a comment
- added reputation counter over user avatar in top right menu
- minor UX fix - changed copy permalink icon to be more obvious
- fixed NPE when importing data from SO archive
- added support for Slack/Mattermost/Teams notification filters
- added support for setting a new question template for each space
- added support for having individually assigned moderators for each space
- added support for pre-polulating text inputs on the ask question page
- fixed some minor CSS issues

## `1.56.1` - 2023-09-21
- updated Spring Boot
- updated MathJax which fixes a few bugs
- fixed bug preventing users from applying the favorite tags and 'near me' filters
- added frame-ancestors to CSP header
- fixed typo in html template
- added error reporting when auth request to MS Teams fails

## `1.56.0` - 2023-08-25
- updated Spring Boot
- added new config option `scoold.notifications_as_reports_enabled` to allow admins/mods to get notification copies as reports; added button for deleting all unapproved posts
- improved reports UI, now showing unapproved content which can be approved without leaving the page
- add new option `scoold.mods_access_all_spaces = true` to allow moderators for assigned spaces only; allowed `scoold.posts_need_approval` to be configured per space
- added notification switch for admins/mods for subscribing to new answers
- removed some unnecessary details from the profile page like the IDP badge on the avatar
- fixed a few issues around the import from SO functions
- fixed problems when uploading zip files due to MIME type mismatch
- fixed bug preventing edits when post ID contains punctuation chars
- added option for not sending scope parameter in OAuth2 token requests `scoold.security.oauth.send_scope_to_token_endpoint`

## `1.55.0` - 2023-07-27
- updated Para
- added form for creating new tags on the tags page
- fixed API endpoint for editing spaces in bulk doesn't allow adding the default space
- updated Swagger docs for API
- fixed API endpoint for creating posts does not allow arbitrary IDs
- added alias URL for questions, /questions/{id}
- added 'answered' filter on questions page, fixed bad query syntax errors
- fixed tags autocomplete allows even if tag input when tag creation is disabled
- added new query parameter notificationsDisabled to API to prevent spam when creating posts in bulk
- fixed question created with no tags if tag creation is disabled

## `1.54.1` - 2023-07-01
- updated Spring Boot
- added xml files to whitelist of supported uploads
- fixed bug preventing tags from updating when `tag_creation_allowed = false`
- fixed minor CSS issue - bold text not bold enough
- added error message for users trying to regsiter and login with an email from unapproved domain
- added new option for showing an info banner on top the the /signin pages only, `scoold.welcome_message_prelogin`
- fixed NPE when creating replies in Mattermost when MongoDB is configured as data source
- minor refactoring - moved a method to `ScooldUtils`
- fixed possible race condition when setting the access token on `ParaClient`
- fixed incorrect 'deleted user' shown as author of questions on the /profile page

## `1.54.0` - 2023-06-05
- fixed issue with Mattermost integration which caused inconsistent behavior when posting from an unlinked MM channel
- added Mattermost bot for sending DM notifications
- fixed styling inconsistencies in tabs on Admin page
- added checkbox to delete all data before importing a zipped backup, on Admin page
- fixed issues with Mattermost integration which caused confusing behavior when executing bot commands like ask/answer
- fixed permalink URL in post macro
- added new option for hiding user profiles and users page - scoold.users_discoverability_enabled
- fixed questions with empty tags shown incorrectly in Mattermost integration
- fixed comment form under post not working on AJAX requests
- added support for deep linking (permalinks) to comments
- fixed post author shown as deleted user on profile page
- fixed bug in Mattermost integration resulting in JSON raw string sent as DMs
- fixed Hebrew language not loaded properly and not shown in list of available translations

## `1.53.0` - 2023-05-05
- added Italian translation
- added new option for restricting the creation of new tags by users, scoold.tag_creation_allowed = true
- updated language files with new machine-translated strings
- fixed a few untranslated parts of Scoold
- fixed expired label for API keys
- fixed bug which breaks JS code when an unescaped apostrophe is contained in custom welcome messages
- fixed inconsistency - spaces dropdown menu not showing default space for admins/mods
- fixed issues with default space duplication which resulted in broken All Spaces filter
- fixed possible space duplication when new users are created
- fixed NPE in ScooldUtils
- fixed possible space duplication and overall performance when loading spaces and creating users
- fixed questions and answers on profile page not showing correct results, missing sticky posts, etc
- fixed bug in Mattermost integration which causes bot name to change when show post button is clicked
- updated dependencies

## `1.52.3` - 2023-03-20
- fixed bug causing the reply button to not work in Mattermost messages
- fixed broken links to posts in Mattermost integration
- fixed slowness while generating sitemap

## `1.52.2` - 2023-03-09
- updated SnakeYAML to 2.0
- fixed bug when accepting answers leading to unlimited reputation gains
- fixed default space shown twice in select inputs and a few other places
- fixed default space shown twice in menu and on profile page
- fixed sitemap.xml not containing links to all questions

## `1.52.1` - 2023-02-16
- updated dependencies
- added additional notification settings for team chat DMs (Slack, MM, Teams) on common events
- fixed API listUsers endpoint not returning embedded user objects
- added search commands to Teams chat bot which return results as a DM
- fixed access log not disabled when scoold.file_logger_level=OFF
- fixed minor logback configuration issue
- fixed bug breaking the admin mode switch in the navbar
- added new property to Post class - approvalTimestamp indicating the time when an answer was accepted
- updated the launch configuration file app.gae.yml for Google App Engine
- fixed reply notifications not sent to chat channels when the question's author has replied to themself"
- fixed API not allowing password changes
- fixed bug preventing edits of Slack/Teams/MM destination channels on admin page
- fixed bug showing an incorrect default space name

## `1.52.0` - 2023-01-15
- updated Para client
- fixed broken checkbox for modifying spaces on admin page
- refactoring: moved logic for reading and updating all objects to ParaClient, resulting in much cleaner and safer code
- fixed broken image link for default avatars in summary emails
- added new option to configure a logo for dark mode, scoold.logo_dark_url
- added support for assigning spaces to all users from the UI and fixed the spaces API
- fixed possible infinite redirect loop
- fixed question box not clickable on mobile
- added clickable links to custom badges for browsing users with same badge
- fixed init message on startup not showing actual Para endpoint when custom context path is used
- added support for toggling admin/mod role from the UI to prevent accidental edits
- added new option to configure min required tags per question - scoold.min_tags_per_post
- added support for editing badges in bulk for multiple users at a time
- added advanced filtering options and compact view mode on the users page for admins and moderators
- fixed bug which caused no results to be shown when the default space is selected in the menu
- added option for users to change their emails
- fixed user search box too hidden on Users page
- added AWS STS dependency
- fixed timeout when fetching MS Teams channels list by making the task async
- fixed not all channels listed in MS Teams integration when selecting a webhook target
- minor fix for API bad request error message
- added new option to disable negative votes scoold.downvotes_enabled
- fixed sign up page is still accessible even if password auth is disabled
- fixed CC copyright line in footer not hidden when branding is disabled
- updated API docs

## `1.52.0` - 2023-01-15
- updated Para client
- fixed broken checkbox for modifying spaces on admin page
- refactoring: moved logic for reading and updating all objects to ParaClient, resulting in much cleaner and safer code
- fixed broken image link for default avatars in summary emails
- added new option to configure a logo for dark mode, scoold.logo_dark_url
- added support for assigning spaces to all users from the UI and fixed the spaces API
- fixed possible infinite redirect loop
- fixed question box not clickable on mobile
- added clickable links to custom badges for browsing users with same badge
- fixed init message on startup not showing actual Para endpoint when custom context path is used
- added support for toggling admin/mod role from the UI to prevent accidental edits
- added new option to configure min required tags per question - scoold.min_tags_per_post
- added support for editing badges in bulk for multiple users at a time
- added advanced filtering options and compact view mode on the users page for admins and moderators
- fixed bug which caused no results to be shown when the default space is selected in the menu
- added option for users to change their emails
- fixed user search box too hidden on Users page
- added AWS STS dependency
- fixed timeout when fetching MS Teams channels list by making the task async
- fixed not all channels listed in MS Teams integration when selecting a webhook target
- minor fix for API bad request error message
- added new option to disable negative votes scoold.downvotes_enabled
- fixed sign up page is still accessible even if password auth is disabled
- fixed CC copyright line in footer not hidden when branding is disabled
- updated API docs

## `1.52.0` - 2023-01-15
- updated Para client
- fixed broken checkbox for modifying spaces on admin page
- refactoring: moved logic for reading and updating all objects to ParaClient, resulting in much cleaner and safer code
- fixed broken image link for default avatars in summary emails
- added new option to configure a logo for dark mode, scoold.logo_dark_url
- added support for assigning spaces to all users from the UI and fixed the spaces API
- fixed possible infinite redirect loop
- fixed question box not clickable on mobile
- added clickable links to custom badges for browsing users with same badge
- fixed init message on startup not showing actual Para endpoint when custom context path is used
- added support for toggling admin/mod role from the UI to prevent accidental edits
- added new option to configure min required tags per question - scoold.min_tags_per_post
- added support for editing badges in bulk for multiple users at a time
- added advanced filtering options and compact view mode on the users page for admins and moderators
- fixed bug which caused no results to be shown when the default space is selected in the menu
- added option for users to change their emails
- fixed user search box too hidden on Users page
- added AWS STS dependency
- fixed timeout when fetching MS Teams channels list by making the task async
- fixed not all channels listed in MS Teams integration when selecting a webhook target
- minor fix for API bad request error message
- added new option to disable negative votes scoold.downvotes_enabled
- fixed sign up page is still accessible even if password auth is disabled
- fixed CC copyright line in footer not hidden when branding is disabled
- updated API docs

## `1.51.3` - 2022-12-19
- fixed styling for user profile boxes in RTL mode (i18n)
- added new option to override the dark stylesheet only when dark mode is enabled
- fixed dark mode CSS could not be overridden with user-defined styles
- fixed direct link to private space not working after login
- fixed bug preventing Scoold from connecting to a Para server which is deployed under a custom context path
- added option to disable logging to file `scoold.file_logger_level = 'OFF'`

## `1.51.2` - 2022-12-09
- fixed bug where approve answer button was hidden for post authors
- fixed API Swagger docs not showing correct server URL when a context path is set
- fixed 404 on redirect after post actions are performed under specific context path
- fixed default space not assigned when scoold.auto_assign_spaces = 'default' is explicitly set
- fixed merge post button not hidden for regular users
- added 405 error exception handler to take care of log spam
- updated deploy scripts and API docs
- fixed bug which caused OAuth2 delegated admin groups to be reset when visiting the Admin page
- refactored option scoold.security.oauth.appid_in_state_param_enabled

## `1.51.1` - 2022-11-17
- fixed returnto redirect broken when visiting a link to a private space
- minor fix in ScooldConfig docs
- fixed CSS issues with fixed nav enabled
- fixed file upload 403 error code returned if allowed formats overwrite default ones without MIME type specified
- added more verbose logging for user groups changes via SCIM
- fixed a few issues around SCIM provisioning
- fixed issue where questions in space would not be updated when space is renamed
- added new method in HttpUtils for determining the request origin

## `1.51.0` - 2022-11-10
- updated Para client
- fixed creating a question in the default space from another space doesn't work as expected
- fixed spaces menu should be sorted alphabetically
- fixed LDAP auth filter group assignment from LDAP attributes not working with memberOf authorities/groups
- added more verbose logging for failed requests to the MS Teams Graph API
- fixed build
- added new option scoold.security.oauth.state_param_enabled for working around issues with the state param and some IDPs
- added new query parameter includeReplies=true to API /api/posts to return all questions and answers in a single request
- added new option scoold.answers_approved_by to control who can accept answers
- fixed typos in Swagger API document
- fixed broken default tag option when creating new questions, making it impossible to have a question without tags
- updated Jose JWT
- fixed typos in Danish translation

## `1.50.5` - 2022-10-27
- updated Para client
- updated Spring Boot
- fixed broken links when Scoold is deployed under a different context path
- added support for having a few special charaters in tags
- fixed build
- updated Para client
- added new API method for editing question tags
- updated AWS SDK

## `1.50.4` - 2022-10-13
- added button for admins to delete all reports
- added rate limiting when creating reports, questions or answers
- updated Para client
- updated dependencies
- added option to hide the Microsoft login button
- fixed crash on startup when using a custom S3 endpoint URL and region is not set in ENV

## `1.50.3` - 2022-09-30
- added configuration option to disable Mattermost authentication and login button
- updated Spring Boot
- fixed bug limiting the maximum number of favorite tags to 5, instead of 50
- fixed bug where summary emails would be sent without a subject
- added support for overriding the S3 endpoint URI for use with S3-compatible storage providers other than AWS
- added logback.xml
- added additional subscribe-to-thread button, aka notification bell icon, closes #344
- fixed bug where moderators and admins are shown incorrectly in search results when editing user spaces in bulk

## `1.50.2` - 2022-09-02
- updated Para to 1.46.2
- fixed CSP violation error when scoold.security.ldap.is_local is enabled
- added new SAML option for turning off NameID requirement, scoold.security.saml.security.want_nameid
- fixed bug preventing profile pictures to be set when creating users through the API
- fixed bug causing moderators to be hidden from the list of users in the default space
- fixed issue with the Nice Profile badge
- updated Dutch translation file
- fixed minor bug causing avatar changed by admin to also change admin's own avatar temporarily
- added configuration property scoold.security.ldap.ad_mode_enabled for enabling AD auth explicitly
- fixed typo in configuration documentation
- fixed HTTP 406 error when calling the backup API from Swagger
- fixed bug preventing uploading files with uppercase names
- fixed CSS overflow in pre tag

## `1.50.1` - 2022-07-12
- added new option to change the number of results when mentioning users
- updated Spring Boot to 2.7.1
- fixed incorrect indication of upvotes and downvotes on profile page
- fixed a few issues with returned results when searching for users to mention
- fixed z-index CSS for emoji picker
- fixed possible content injection if CSP is explicitly disabled

## `1.50.0` - 2022-06-22
- added options to allow target attribute for custom links in navbar
- fixed languages page should only show list of available translations
- added support for custom badges in user profiles
- fixed badge order in users automcomplete
- updated JWT library to 9.23
- minor fix in config docs
- added extra details to differentiate users they're selected to be mentioned
- added new configuration option scoold.user_autocomplete_details_enabled = false
- fixed profile pic CSS and broken emoji picker on firefox
- fixed mentions dropdown should not close when typing spaces
- fixed broken link to post in mention nonitification emails
- added emoji picker
- fixed mentioning users by last name not working
- updated the Ubuntu installer script
- fixed bug which caused user duplication when importing data from SO
- fixed vote indicator only visible after refresh

## `1.49.7` - 2022-06-09
- updated dependencies
- fixed password should be auto-generated if missing when creating users via API
- fixed bug in `ApiController` preventing the creation of new users via API
- added visual indicators for whichever vote was cast by the current user
- refactoring: renamed utility method `fetchProfiles()` to `getProfiles()`
- fixed bug causing reputation to drop on downvotes but not get restored on upvotes
- fixed search hints not hidden when closing the search box
- fixed compact view checkbox not reset when filter drawer is closed
- fixed profile box for questions showing 'deleted user' on Profile > Favorites
- fixed votes go over the limit if cast in quick succession

## `1.49.6` - 2022-05-27
- updated Para client to 1.46.0
- fixed several bugs in the code responsible for importing data from SO
- fixed group mapping should only happen for OAuth2 users
- fixed padding in the backups section on the admin page
- updated Spring Boot to 2.7.0
- fixed assets version number should be different than the Scoold version for better security
- fixed git revision should not be used for assets versioning

## `1.49.5` - 2022-05-13
- updated Para client to 1.45.10
- fixed Scoold log files should be prefixed with 'scoold' rather than 'para'
- fixed unhandled exceptions in UploadController resulting in stalled upload progress on the client side
- fixed mentions not rendered when posting a new answer
- fixed file uploading stalls when using the S3 storage provider
- fixed config file should not be saved locally on first startup if `config.url` is set
- fixed bug in client side code, preventing the rendering of mentions

## `1.49.4` - 2022-04-30
- fixed OAuth2 groups mapping attribute name should be blank by default
- fixed exception not declared
- fixed EXIF data should be removed from uploaded pictures
- fixed link to target in reports not absolute
- fixed profile name not limited in length
- fixed feed.xml and sitemap.xml show content even when default space is not public
- fixed moderators should be able to approve answers
- added option to enable/disable sitemap generation

## `1.49.3` - 2022-04-09
- fixed automatic group assignment using claims from OAuth2 providers
- updated Para client
- fixed startup code by using `SpringApplicationBuilder`
- updated Heroku and GAE launch templates

## `1.49.2` - 2022-04-01
- updated Para client
- added web manifest and service worker, thus making Scoold a PWA
- updated Spring Boot and Para client
- added cache-busting revision parameter to static assets
- added webmanifest file generator
- added Version class for keeping the exact release version of Scoold
- added response compression
- added title to search icon button in navbar
- removed touchstart event in clientside code

## `1.49.1` - 2022-03-28
- fixed search filter for answered questions
- excluded Jackson databind from Spring Boot
- updated Para Client to 1.45.3
- added support for uploading avatars to Cloudinary
- added Cloudinary SDK
- added translation strings for RSS feed
- updated AWS SDK
- added lots of minor visual tweaks and CSS styling, updated MaterializeCSS, EasyMDE plugins
- updated Nimbus JWT to 9.21
- fixed app secret should be auto-generated when Scoold's configuration is initialized
- fixed 504 timeout errors when restoring from backup, if Scoold is running behind a proxy and restore job takes > 60s

## `1.49.0` - 2022-03-07
- updated Para to 1.45.1
- added 'rebuild index' button to Admin page
- fixed clearing a config property which was modified via API does't work
- added Facebook app ID notice for changed login flow
- removed Facebook SDK completely from /signin page, in favor of a simple web redirect
- fixed minor issue in WebhooksController
- added explanation text when there are no reports found
- added support for auto-init in docker-compose file
- fixed application.conf should automatically be created if missing
- added support for auto-initialization of the Scoold Para app, thus removing the need for any operations with the Para CLI tool
- added support for a new custom webhook event 'config.update'
- fixed webhook triggering should be allowed from the API
- refactoring - removed static fields holding config values from ScooldServer
- updated API docs to include new config methods
- major refactoring around Config - reorganized and centralized all config properties
- fixed a few issues around password reset functionality

## `1.48.2` - 2022-02-17
- fixed bug which prevented more complex assignment of groups and spaces from claims returned by an OAuth2 IDP
- fixed NPE in Teams integration, preventing asking questions from the @bot message dialog
- fixed 405 error when posting an answer from a specific /write URL
- fixed write answer button visible when question is closed
- fixed CSS class in footer when an RTL language is selected
- updated JWT library

## `1.48.1` - 2022-02-09
- fixed profile picture changes not persisted
- fixed warning for using root app displayed incorrectly sometimes
- added log message if OAuth2 user is locked out due to insufficient role privileges

## `1.48.0` - 2022-02-07
- minor refactoring
- Release v1.48.0.
- added support for JSON pointers in para.security.oauth.groups_attribute_name for advanced roles mapping
- fixed connection error message should be printed out when Scoold is connected to a non-existent app
- added warning in logs when Scoold is connected to the root Para app
- fixed signature error when Slack sends ping requests to Scoold
- updated dockerfile
- bumped year in license headers
- added log message indicating an invalid Slack request signature
- fixed password reset link not sent sometimes
- dockerfile
- updated Spring Boot to 2.6.3
- fixed changing the main logo should be reflected in transactional emails, making branding more consistent
- updated Para client to 1.43.4
- added delete protection for valuable content - questions with answers and accepted answers
- changed file uplaoads to Imgur to only work for avatars now
- added support for uploading avatars to cloud-based image services like Imgur, Cloudinary
- fixed space selection menu not being clear enough
- updated AWS SDK
- changed order of all spaces in dropdown menu
- fixed all spaces label
- changed all spaces to be the default view upon fist login
- removed unused configuration property para.vatar_validation_enabled
- updated AWS and Azure SDKS
- exposed file upload methods in the API controller
- updated translation strings
- fixed missing translation strings on question filter

## `1.47.2` - 2022-01-04

- fixed sort filter not changing
- updated Para to 1.43.3
- added support for ReCAPTCHA on signup and password reset pages

## `1.47.1` - 2021-12-30

- updated Para client to 1.43.1, switched to Java 11
- moved comment section above the post actions bar
- fixed custom theme caching
- fixed possible open redirect in `QuestionsController`
- fixed possible (low-severity) CSRF involving space cookies by using `SameSite=Strict` flag
- fixed user JWT token not invalidated on logout
- updated Spring Boot to 2.6.2
- fixed redirect loop in /reports
- heroku java 11 migration
- fixed webhook event `comment.create` not triggered
- added Farsi translation
- fixed slowdown due to multiple redundant requests to Para API when list of spaces is empty
- increased the default max. comment length from 255 to 600
- fixed comment line breaks ignored
- fixed error message when return-to URI is invalid
- fixed media recording JS code
- improved UX around comment and answer form inputs, added new option `para.always_hide_comment_forms`
- fixed `Permissions-Policy` header

## `1.47.0` - 2021-11-26

- updated Para client to 1.42.0
- fixed all JS code should be stripped from inline CSS
- switched to a more secure login mechanism using short-lived ID tokens (**requires latest version of Para!**)
- changed auth cookie name to default to the Para app id - **this may log out users!**
- added new security config option - `para.security.one_session_per_user = true`
- added `Permissions-Policy` header
- fixed missing important properties on exported objects which have `JsonIgnore` annotation
- added support for media recording and uploading from mic/webcam
- minor fixes in `UploadController` to allow media uploads
- fixed CSP header to prevent errors with Google Maps, added new config option `para.media_recording_allowed`

## `1.46.5` - 2021-11-15

- updated Spring Boot to 2.5.6
- added note in `api.yaml`
- fixed exception `ClassNotFoundException: RuntimeDelegateImpl` when calling the Scoold API
- fixed a few HTML errors
- fixed app manifest for MS Teams

## `1.46.4` - 2021-11-09

- fixed Scoold API doesn't accept Para super tokens or JWTs generated with para-cli 
- fixed exception message when API returns 401 
- fixed feedback page still visible even if `para.is_default_space_public = false`
- updated `installer.sh` 
- fixed NPE in `HttpUtils` 
- fixed minor redirect vulnerability in `HttpUtils`
- added `.editorconfig` 
- updated Para client to 1.41.3 
- fixed connection retry logic on startup broken after updating `ParaClient`
- added options to completely turn off email notifications 
- fixed signout button having different color than the theme 5
- fixed `opensearch.xml` not properly translated 
- fixed text in email notifications not properly translated 
- fixed security issue - possible to inject HTML in notification emails

## `1.46.3` - 2021-10-04

- updated Para client to `1.41.2`, fixing critical errors when registering users
- fixed unescaped <> chars cause invalid search query syntax errors

## `1.46.2` - 2021-10-04

- fixed critical issue with host verification in Para client when using SSL

## `1.46.0` - 2021-10-04

- **fixed Java 17 compatibility issue by updating to the new Para client**
- added ability to rename spaces
- added space select field to new question form
- added support for saving full threads from Slack/Teams/Mattermost to Scoold
- added option to disable Gravatars if necessary para.gravatars_enabled = true
- added new option to explicitly allow a subset of OAuth2 users into Scoold - `para.security.oauth.users_equivalent_claim_value`
- added option to filter questions having all given tags
- upgraded to Apache HTTP client 5.x
- improved search results for questions, now search is performed on answers and comments within a question
- fixed admin string in Japanese translation
- fixed error messages in logs when Teams integration not enabled
- fixed maxlength not enforced in comments editor box
