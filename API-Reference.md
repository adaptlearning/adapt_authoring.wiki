See below for a list of all APIs exposed by the authoring tool's Node.js server.

# Asset

| Route | Method | Description | Used? |
| ----- | ------ | ----------- | :---: |
| `/api/asset/:id` | `DELETE` |  |  |
| `/api/asset/:id` | `GET` |  |  |
| `/api/asset/:id` | `PATCH` |  |  |
| `/api/asset/:id` | `PUT` |  |  |
| `/api/asset/query` | `GET` |  |  |
| `/api/asset/restore/:id` | `PATCH` |  |  |
| `/api/asset/restore/:id` | `PUT` |  |  |
| `/api/asset/serve/:id` | `GET` |  |  |
| `/api/asset/thumb/:id` | `GET` |  |  |
| `/api/asset/trash/:id` | `PATCH` |  |  |
| `/api/asset/trash/:id` | `PUT` |  |  |
| `/api/asset` | `POST` |  |  |
| `/api/shared/asset/:id` | `GET` |  |  |

# Content

| Route | Method | Description | Used? |
| ----- | ------ | ----------- | :---: |
| `/api/content/:type/:id` | `DELETE` |  |
| `/api/content/:type/:id` | `GET` |  | :ballot_box_with_check: |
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

| Route | Method | Description | Used? |
| ----- | ------ | ----------- | :---: |
| `/api/extension/disable/:courseid` | `POST` |  |
| `/api/extension/enable/:courseid` | `POST` |  |
| `/api/menu/:menuid/makeitso/:courseid` | `POST` |  |
| `/api/theme/:themeid/makeitso/:courseid` | `POST` |  |
| `/api/theme/preview/:themename/:version` | `GET` |  | :ballot_box_with_check: |

## Course

| Route | Method | Description | Used? |
| ----- | ------ | ----------- | :---: |
| `/api/duplicatecourse/:id` | `GET` |  |
| `/api/my/course` | `GET` |  | :ballot_box_with_check: |
| `/api/shared/course` | `GET` |  | :ballot_box_with_check: |

# Content Plugins

| Route | Method | Description | Used? |
| ----- | ------ | ----------- | :---: |
| `/api/upload/contentplugin` | `POST` |  |

## Componenttype

| Route | Method | Description | Used? |
| ----- | ------ | ----------- | :---: |
| `/api/componenttype/:id` | `GET` |  |
| `/api/componenttype/:id` | `PATCH` |  |
| `/api/componenttype/:id` | `PUT` |  |
| `/api/componenttype/checkversion/:id` | `GET` |  |
| `/api/componenttype/update` | `POST` |  |
| `/api/componenttype` | `GET` |  | :ballot_box_with_check: |

## Extensiontype

| Route | Method | Description | Used? |
| ----- | ------ | ----------- | :---: |
| `/api/extensiontype/:id` | `GET` |  |
| `/api/extensiontype/:id` | `PATCH` |  |
| `/api/extensiontype/:id` | `PUT` |  |
| `/api/extensiontype/checkversion/:id` | `GET` |  |
| `/api/extensiontype/update` | `POST` |  |
| `/api/extensiontype` | `GET` |  | :ballot_box_with_check: |

## Menutype

| Route | Method | Description | Used? |
| ----- | ------ | ----------- | :---: |
| `/api/menutype/:id` | `GET` |  |
| `/api/menutype/:id` | `PATCH` |  |
| `/api/menutype/:id` | `PUT` |  |
| `/api/menutype/checkversion/:id` | `GET` |  |
| `/api/menutype/update` | `POST` |  |
| `/api/menutype` | `GET` |  | :ballot_box_with_check: |

## Themetype

| Route | Method | Description | Used? |
| ----- | ------ | ----------- | :---: |
| `/api/themetype/:id` | `GET` |  | :ballot_box_with_check: |
| `/api/themetype/:id` | `PATCH` |  |
| `/api/themetype/:id` | `PUT` |  |
| `/api/themetype/checkversion/:id` | `GET` |  |
| `/api/themetype/update` | `POST` |  |
| `/api/themetype` | `GET` |  |

# Output

| Route | Method | Description | Used? |
| ----- | ------ | ----------- | :---: |
| `/api/output`/:type/preview/:courseid` | `GET` |  |
| `/api/output`/:type/publish/:courseid` | `GET` |  |
| `/download/:tenant/:course/:title/download.zip` | `GET` |  |
| `/download/:tenant/:course` | `GET` |  |
| `/export/:tenant/:course/download.zip` | `GET` |  |
| `/export/:tenant/:course` | `GET` |  |
| `/import` | `POST` |  |
| `/importsource` | `POST` |  |
| `/preview/:tenant/:course/*` | `GET` |  |

# Role

| Route | Method | Description | Used? |
| ----- | ------ | ----------- | :---: |
| `/api/role/:id/assign/:userid` | `POST` |  |
| `/api/role/:id/unassign/:userid` | `POST` |  |
| `/api/role/:id` | `DELETE` |  |
| `/api/role/:id` | `GET` |  |
| `/api/role/:id` | `PATCH` |  |
| `/api/role/:id` | `PUT` |  |
| `/api/role` | `GET` |  |
| `/api/role` | `POST` |  |

# Tenant

| Route | Method | Description | Used? |
| ----- | ------ | ----------- | :---: |
| `/api/tenant/:id` | `DELETE` |  |
| `/api/tenant/:id` | `GET` |  |
| `/api/tenant/:id` | `PATCH` |  |
| `/api/tenant/:id` | `PUT` |  |
| `/api/tenant/query` | `GET` |  |
| `/api/tenant` | `GET` |  |
| `/api/tenant` | `POST` |  |

# User

| Route | Method | Description | Used? |
| ----- | ------ | ----------- | :---: |
| `/api/user/:id` | `DELETE` |  |
| `/api/user/:id` | `GET` |  |
| `/api/user/:id` | `PATCH` |  |
| `/api/user/:id` | `PUT` |  |
| `/api/user/bulkaction` | `PATCH` |  |
| `/api/user/bulkaction` | `PUT` |  |
| `/api/user/invite` | `POST` |  |
| `/api/user/me` | `GET` |  | :ballot_box_with_check: |
| `/api/user/me` | `PATCH` |  |
| `/api/user/me` | `PUT` |  |
| `/api/user/resetpassword` | `POST` |  |
| `/api/user` | `GET` |  |
| `/api/user` | `POST` |  |

# Auth

| Route | Method | Description | Used? |
| ----- | ------ | ----------- | :---: |
| `/api/authcheck` | `GET` |  | :ballot_box_with_check: |
| `/api/login` | `POST` |  | :ballot_box_with_check: |
| `/api/logout` | `POST` |  | :ballot_box_with_check: |
| `/api/userpasswordreset/:token` | `GET` |  |
| `/api/userpasswordreset/:token` | `PATCH` |  |
| `/api/userpasswordreset/:token` | `PUT` |  |
| `/api/createtoken` | `POST` |  |

# Miscellaneous

| Route | Method | Description | Used? |
| ----- | ------ | ----------- | :---: |
| `/` | `GET` | The main entry-point to the application. Renders the index HTML page. | :ballot_box_with_check: |
| `/api/autocomplete/tag` | `GET` |  | :ballot_box_with_check: |
| `/config/config.json` | `GET` | Retrieves the available **client-side** configuration options (note: this is _not_ a complete list of the options in `config/config.json`) | :ballot_box_with_check: |
| `/lang/:lang` | `GET` | Retrieves the language strings for the specified language code for use in the front-end app. | :ballot_box_with_check: |
| `/loading` | `GET` | Renders a loading screen. | :ballot_box_with_check: |
| `/poll/:id` | `GET` |  |
