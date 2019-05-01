See below for a list of all APIs exposed by the authoring tool's Node.js server.

# Asset

| Route | Method | Description |
| ----- | ------ | ----------- |
| `/api/asset/:id` | `DELETE` |  |
| `/api/asset/:id` | `GET` |  |
| `/api/asset/:id` | `PATCH` |  |
| `/api/asset/:id` | `PUT` |  |
| `/api/asset/query` | `GET` |  |
| `/api/asset/restore/:id` | `PATCH` |  |
| `/api/asset/restore/:id` | `PUT` |  |
| `/api/asset/serve/:id` | `GET` |  |
| `/api/asset/thumb/:id` | `GET` |  |
| `/api/asset/trash/:id` | `PATCH` |  |
| `/api/asset/trash/:id` | `PUT` |  |
| `/api/asset` | `POST` |  |
| `/api/shared/asset/:id` | `GET` |  |

# Content

| Route | Method | Description |
| ----- | ------ | ----------- |
| `/api/content/:type/:id` | `DELETE` |  |
| `/api/content/:type/:id` | `GET` |  |
| `/api/content/:type/:id` | `PATCH` |  |
| `/api/content/:type/:id` | `PUT` |  |
| `/api/content/:type/query` | `GET` |  |
| `/api/content/:type/switch/:id/:switchid` | `PATCH` |  |
| `/api/content/:type/switch/:id/:switchid` | `PUT` |  |
| `/api/content/:type` | `GET` |  |
| `/api/content/:type` | `POST` |  |
| `/api/content/clipboard/copy` |`POST` |  |
| `/api/content/clipboard/paste` | `POST` |  |
| `/api/content/schema` | `GET` |  |

## Plugins

| Route | Method | Description |
| ----- | ------ | ----------- |
| `/api/extension/disable/:courseid` | `POST` |  |
| `/api/extension/enable/:courseid` | `POST` |  |
| `/api/menu/:menuid/makeitso/:courseid` | `POST` |  |
| `/api/theme/:themeid/makeitso/:courseid` | `POST` |  |
| `/api/theme/preview/:themename/:version` | `GET` |  |

## Course

| Route | Method | Description |
| ----- | ------ | ----------- |
| `/api/duplicatecourse/:id` | `GET` |  |
| `/api/my/course` | `GET` |  |
| `/api/shared/course` | `GET` |  |

# Content Plugins

| Route | Method | Description |
| ----- | ------ | ----------- |
| `/api/upload/contentplugin` | `POST` |  |

## Componenttype

| Route | Method | Description |
| ----- | ------ | ----------- |
| `/api/componenttype/:id` | `GET` |  |
| `/api/componenttype/:id` | `PATCH` |  |
| `/api/componenttype/:id` | `PUT` |  |
| `/api/componenttype/checkversion/:id` | `GET` |  |
| `/api/componenttype/update` | `POST` |  |
| `/api/componenttype` | `GET` |  |

## Extensiontype

| Route | Method | Description |
| ----- | ------ | ----------- |
| `/api/extensiontype/:id` | `GET` |  |
| `/api/extensiontype/:id` | `PATCH` |  |
| `/api/extensiontype/:id` | `PUT` |  |
| `/api/extensiontype/checkversion/:id` | `GET` |  |
| `/api/extensiontype/update` | `POST` |  |
| `/api/extensiontype` | `GET` |  |

## Menutype

| Route | Method | Description |
| ----- | ------ | ----------- |
| `/api/menutype/:id` | `GET` |  |
| `/api/menutype/:id` | `PATCH` |  |
| `/api/menutype/:id` | `PUT` |  |
| `/api/menutype/checkversion/:id` | `GET` |  |
| `/api/menutype/update` | `POST` |  |
| `/api/menutype` | `GET` |  |

## Themetype

| Route | Method | Description |
| ----- | ------ | ----------- |
| `/api/themetype/:id` | `GET` |  |
| `/api/themetype/:id` | `PATCH` |  |
| `/api/themetype/:id` | `PUT` |  |
| `/api/themetype/checkversion/:id` | `GET` |  |
| `/api/themetype/update` | `POST` |  |
| `/api/themetype` | `GET` |  |

# Output

| Route | Method | Description |
| ----- | ------ | ----------- |
| `/api/out`PUT`/:type/preview/:courseid` | `GET` |  |
| `/api/out`PUT`/:type/publish/:courseid` | `GET` |  |
| `/download/:tenant/:course/:title/download.zip` | `GET` |  |
| `/download/:tenant/:course` | `GET` |  |
| `/export/:tenant/:course/download.zip` | `GET` |  |
| `/export/:tenant/:course` | `GET` |  |
| `/import` | `POST` |  |
| `/importsource` | `POST` |  |
| `/preview/:tenant/:course/*` | `GET` |  |

# Role

| Route | Method | Description |
| ----- | ------ | ----------- |
| `/api/role/:id/assign/:userid` | `POST` |  |
| `/api/role/:id/unassign/:userid` | `POST` |  |
| `/api/role/:id` | `DELETE` |  |
| `/api/role/:id` | `GET` |  |
| `/api/role/:id` | `PATCH` |  |
| `/api/role/:id` | `PUT` |  |
| `/api/role` | `GET` |  |
| `/api/role` | `POST` |  |

# Tenant

| Route | Method | Description |
| ----- | ------ | ----------- |
| `/api/tenant/:id` | `DELETE` |  |
| `/api/tenant/:id` | `GET` |  |
| `/api/tenant/:id` | `PATCH` |  |
| `/api/tenant/:id` | `PUT` |  |
| `/api/tenant/query` | `GET` |  |
| `/api/tenant` | `GET` |  |
| `/api/tenant` | `POST` |  |

# User

| Route | Method | Description |
| ----- | ------ | ----------- |
| `/api/user/:id` | `DELETE` |  |
| `/api/user/:id` | `GET` |  |
| `/api/user/:id` | `PATCH` |  |
| `/api/user/:id` | `PUT` |  |
| `/api/user/bulkaction` | `PATCH` |  |
| `/api/user/bulkaction` | `PUT` |  |
| `/api/user/invite` | `POST` |  |
| `/api/user/me` | `GET` |  |
| `/api/user/me` | `PATCH` |  |
| `/api/user/me` | `PUT` |  |
| `/api/user/resetpassword` | `POST` |  |
| `/api/user` | `GET` |  |
| `/api/user` | `POST` |  |

# Auth

| Route | Method | Description |
| ----- | ------ | ----------- |
| `/api/authcheck` | `GET` |  |
| `/api/login` | `POST` |  |
| `/api/logout` | `POST` |  |
| `/api/userpasswordreset/:token` | `GET` |  |
| `/api/userpasswordreset/:token` | `PATCH` |  |
| `/api/userpasswordreset/:token` | `PUT` |  |
| `/api/createtoken` | `POST` |  |

# Miscellaneous

| Route | Method | Description |
| ----- | ------ | ----------- |
| `/` | `GET` | The main entry-point to the application. Renders the index HTML page. |
| `/api/autocomplete/tag` | `GET` |  |
| `/config/config.json` | `GET` | Retrieves the available **client-side** configuration options (note: this is _not_ a complete list of the options in `config/config.json`) |
| `/lang/:lang` | `GET` | Retrieves the language strings for the specified language code for use in the front-end app. |
| `/loading` | `GET` | Renders a loading screen. |
| `/poll/:id` | `GET` |  |
