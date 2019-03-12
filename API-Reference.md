# Asset

| Route | Method |
| ----- | ------ |
| `/api/asset/:id` | `DELETE` |
| `/api/asset/:id` | `GET` |
| `/api/asset/:id` | `PATCH` |
| `/api/asset/:id` | `PUT` |
| `/api/asset/query` | `GET` |
| `/api/asset/restore/:id` | `PATCH` |
| `/api/asset/restore/:id` | `PUT` |
| `/api/asset/serve/:id` | `GET` |
| `/api/asset/thumb/:id` | `GET` |
| `/api/asset/trash/:id` | `PATCH` |
| `/api/asset/trash/:id` | `PUT` |
| `/api/asset` | post |
| `/api/shared/asset/:id` | `GET` |

# Content

| Route | Method |
| ----- | ------ |
| `/api/content/:type/:id` | `DELETE` |
| `/api/content/:type/:id` | `GET` |
| `/api/content/:type/:id` | `PATCH` |
| `/api/content/:type/:id` | `PUT` |
| `/api/content/:type/query` | `GET` |
| `/api/content/:type/switch/:id/:switchid` | `PATCH` |
| `/api/content/:type/switch/:id/:switchid` | `PUT` |
| `/api/content/:type` | `GET` |
| `/api/content/:type` | post |
| `/api/content/clipboard/copy` | post |
| `/api/content/clipboard/paste` | post |
| `/api/content/schema` | `GET` |

## Plugins

| Route | Method |
| ----- | ------ |
| `/api/extension/disable/:courseid` | post |
| `/api/extension/enable/:courseid` | post |
| `/api/menu/:menuid/makeitso/:courseid` | post |
| `/api/theme/:themeid/makeitso/:courseid` | post |
| `/api/theme/preview/:themename/:version` | `GET` |

## Course

| Route | Method |
| ----- | ------ |
| `/api/duplicatecourse/:id` | `GET` |
| `/api/my/course` | `GET` |
| `/api/shared/course` | `GET` |

# Content Plugins

| Route | Method |
| ----- | ------ |
| `/api/upload/contentplugin` | post |

## Componenttype

| Route | Method |
| ----- | ------ |
| `/api/componenttype/:id` | `GET` |
| `/api/componenttype/:id` | `PATCH` |
| `/api/componenttype/:id` | `PUT` |
| `/api/componenttype/checkversion/:id` | `GET` |
| `/api/componenttype/update` | post |
| `/api/componenttype` | `GET` |

## Extensiontype

| Route | Method |
| ----- | ------ |
| `/api/extensiontype/:id` | `GET` |
| `/api/extensiontype/:id` | `PATCH` |
| `/api/extensiontype/:id` | `PUT` |
| `/api/extensiontype/checkversion/:id` | `GET` |
| `/api/extensiontype/update` | post |
| `/api/extensiontype` | `GET` |

## Menutype

| Route | Method |
| ----- | ------ |
| `/api/menutype/:id` | `GET` |
| `/api/menutype/:id` | `PATCH` |
| `/api/menutype/:id` | `PUT` |
| `/api/menutype/checkversion/:id` | `GET` |
| `/api/menutype/update` | post |
| `/api/menutype` | `GET` |

## Themetype

| Route | Method |
| ----- | ------ |
| `/api/themetype/:id` | `GET` |
| `/api/themetype/:id` | `PATCH` |
| `/api/themetype/:id` | `PUT` |
| `/api/themetype/checkversion/:id` | `GET` |
| `/api/themetype/update` | post |
| `/api/themetype` | `GET` |

# Out`PUT`

| Route | Method |
| ----- | ------ |
| `/api/out`PUT`/:type/preview/:courseid` | `GET` |
| `/api/out`PUT`/:type/publish/:courseid` | `GET` |
| `/download/:tenant/:course/:title/download.zip` | `GET` |
| `/download/:tenant/:course` | `GET` |
| `/export/:tenant/:course/download.zip` | `GET` |
| `/export/:tenant/:course` | `GET` |
| `/import` | post |
| `/importsource` | post |
| `/preview/:tenant/:course/*` | `GET` |

# Role

| Route | Method |
| ----- | ------ |
| `/api/role/:id/assign/:userid` | post |
| `/api/role/:id/unassign/:userid` | post |
| `/api/role/:id` | `DELETE` |
| `/api/role/:id` | `GET` |
| `/api/role/:id` | `PATCH` |
| `/api/role/:id` | `PUT` |
| `/api/role` | `GET` |
| `/api/role` | post |

# Tenant

| Route | Method |
| ----- | ------ |
| `/api/tenant/:id` | `DELETE` |
| `/api/tenant/:id` | `GET` |
| `/api/tenant/:id` | `PATCH` |
| `/api/tenant/:id` | `PUT` |
| `/api/tenant/query` | `GET` |
| `/api/tenant` | `GET` |
| `/api/tenant` | post |

# User

| Route | Method |
| ----- | ------ |
| `/api/user/:id` | `DELETE` |
| `/api/user/:id` | `GET` |
| `/api/user/:id` | `PATCH` |
| `/api/user/:id` | `PUT` |
| `/api/user/bulkaction` | `PATCH` |
| `/api/user/bulkaction` | `PUT` |
| `/api/user/invite` | post |
| `/api/user/me` | `GET` |
| `/api/user/me` | `PATCH` |
| `/api/user/me` | `PUT` |
| `/api/user/resetpassword` | post |
| `/api/user` | `GET` |
| `/api/user` | post |

# Auth

| Route | Method |
| ----- | ------ |
| `/api/authcheck` | `GET` |
| `/api/login` | post |
| `/api/logout` | post |
| `/api/userpasswordreset/:token` | `GET` |
| `/api/userpasswordreset/:token` | `PATCH` |
| `/api/userpasswordreset/:token` | `PUT` |
| `/api/createtoken` | post |

# Miscellaneous

| Route | Method |
| ----- | ------ |
| `/` | `GET` |
| `/api/autocomplete/tag` | `GET` |
| `/config/config.json` | `GET` |
| `/lang/:lang` | `GET` |
| `/loading` | `GET` |
| `/poll/:id` | `GET` |
