See below for a list of all API endpoints exposed by the authoring tool's Node.js server.

_**Note:** this API will be deprecated in the near future in favour of [API v1.5](API-Reference-v1.5), and then [API v2.0](API-Reference-v2.0). If you're unsure which API version to develop against, ask on [Gitter](https://gitter.im/adaptlearning/adapt_authoring)._

_:ballot_box_with_check: Used by front-end&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:alien: Unused by front-end_

# Asset

| Route | Method | Description | Used? |
| ----- | ------ | ----------- | :---: |
| `/api/asset/:id` | `DELETE` |  | :alien: |
| `/api/asset/:id` | `GET` |  | :alien: |
| `/api/asset/:id` | `PATCH` |  | :alien: |
| `/api/asset/:id` | `PUT` |  | :ballot_box_with_check: |
| `/api/asset/query` | `GET` |  | :ballot_box_with_check: |
| `/api/asset/restore/:id` | `PATCH` |  | :alien: |
| `/api/asset/restore/:id` | `PUT` |  | :ballot_box_with_check: |
| `/api/asset/serve/:id` | `GET` |  | :ballot_box_with_check: |
| `/api/asset/thumb/:id` | `GET` |  | :ballot_box_with_check: |
| `/api/asset/trash/:id` | `PATCH` |  | :alien: |
| `/api/asset/trash/:id` | `PUT` |  | :ballot_box_with_check: |
| `/api/asset` | `POST` |  | :ballot_box_with_check: |
| `/api/shared/asset/:id` | `GET` |  | :alien: |

# Auth

| Route | Method | Description | Used? |
| ----- | ------ | ----------- | :---: |
| `/api/authcheck` | `GET` |  | :ballot_box_with_check: |
| `/api/createtoken` | `POST` |  | :ballot_box_with_check: |
| `/api/login` | `POST` |  | :ballot_box_with_check: |
| `/api/logout` | `POST` |  | :ballot_box_with_check: |
| `/api/userpasswordreset/:token` | `GET` |  | :ballot_box_with_check: |
| `/api/userpasswordreset/:token` | `PATCH` |  | :ballot_box_with_check: |
| `/api/userpasswordreset/:token` | `PUT` |  |

# Content

| Route | Method | Description | Used? | Notes |
| ----- | ------ | ----------- | :---: | :---: |
| `/api/content/:type/:id` | `DELETE` |  | :ballot_box_with_check: |
| `/api/content/:type/:id` | `GET` |  | :ballot_box_with_check: |
| `/api/content/:type/:id` | `PATCH` |  | :ballot_box_with_check: | [:anchor:](#contentpatch) |
| `/api/content/:type/:id` | `PUT` |  | :ballot_box_with_check: |
| `/api/content/:type/query` | `GET` |  | :alien: |
| `/api/content/:type/switch/:id/:switchid` | `PATCH` |  | :alien: |
| `/api/content/:type/switch/:id/:switchid` | `PUT` |  | :alien: |
| `/api/content/:type` | `GET` |  | :ballot_box_with_check: |
| `/api/content/:type` | `POST` |  | :ballot_box_with_check: |
| `/api/content/clipboard/copy` |`POST` |  | :ballot_box_with_check: |
| `/api/content/clipboard/paste` | `POST` |  | :ballot_box_with_check: |
| `/api/content/schema` | `GET` |  | :ballot_box_with_check: |
| `/api/autocomplete/tag` | `GET` |  | :ballot_box_with_check: |

## Plugins

| Route | Method | Description | Used? |
| ----- | ------ | ----------- | :---: |
| `/api/extension/disable/:courseid` | `POST` |  | :ballot_box_with_check: |
| `/api/extension/enable/:courseid` | `POST` |  | :ballot_box_with_check: |
| `/api/menu/:menuid/makeitso/:courseid` | `POST` |  | :ballot_box_with_check: |
| `/api/theme/:themeid/makeitso/:courseid` | `POST` |  | :ballot_box_with_check: |
| `/api/theme/preview/:themename/:version` | `GET` |  | :ballot_box_with_check: |

## Course

| Route | Method | Description | Used? |
| ----- | ------ | ----------- | :---: |
| `/api/duplicatecourse/:id` | `GET` |  | :ballot_box_with_check: |
| `/api/my/course` | `GET` |  | :ballot_box_with_check: |
| `/api/shared/course` | `GET` |  | :ballot_box_with_check: |

# Content Plugins

| Route | Method | Description | Used? |
| ----- | ------ | ----------- | :---: |
| `/api/upload/contentplugin` | `POST` |  | :ballot_box_with_check: |

## Componenttype

| Route | Method | Description | Used? |
| ----- | ------ | ----------- | :---: |
| `/api/componenttype/:id` | `GET` |  |
| `/api/componenttype/:id` | `PATCH` |  |
| `/api/componenttype/:id` | `PUT` |  |
| `/api/componenttype/checkversion/:id` | `GET` |  | :ballot_box_with_check: |
| `/api/componenttype/update` | `POST` |  |
| `/api/componenttype` | `GET` |  | :ballot_box_with_check: |

## Extensiontype

| Route | Method | Description | Used? |
| ----- | ------ | ----------- | :---: |
| `/api/extensiontype/:id` | `GET` |  |
| `/api/extensiontype/:id` | `PATCH` |  |
| `/api/extensiontype/:id` | `PUT` |  |
| `/api/extensiontype/checkversion/:id` | `GET` |  | :ballot_box_with_check: |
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
| `/api/themetype/:id` | `GET` |  |  |
| `/api/themetype/:id` | `PATCH` |  |
| `/api/themetype/:id` | `PUT` |  |
| `/api/themetype/checkversion/:id` | `GET` |  | :ballot_box_with_check: |
| `/api/themetype/update` | `POST` |  |
| `/api/themetype` | `GET` |  | :ballot_box_with_check: |

# Output

| Route | Method | Description | Used? |
| ----- | ------ | ----------- | :---: |
| `/api/output/:type/preview/:courseid` | `GET` |  | :ballot_box_with_check: |
| `/api/output/:type/publish/:courseid` | `GET` |  | :ballot_box_with_check: |

## Non-API
The below routes are not passed through the API router, but should be.

| Route | Method | Description | Used? |
| ----- | ------ | ----------- | :---: |
| `/download/:tenant/:course/:title/download.zip` | `GET` |  | :ballot_box_with_check: |
| `/download/:tenant/:course` | `GET` |  | :ballot_box_with_check: |
| `/export/:tenant/:course/download.zip` | `GET` |  | :ballot_box_with_check: |
| `/export/:tenant/:course` | `GET` |  | :ballot_box_with_check: |
| `/import` | `POST` |  | :alien: |
| `/importsource` | `POST` |  | :ballot_box_with_check: |

# Role

| Route | Method | Description | Used? |
| ----- | ------ | ----------- | :---: |
| `/api/role/:id/assign/:userid` | `POST` |  | :ballot_box_with_check: |
| `/api/role/:id/unassign/:userid` | `POST` |  | :ballot_box_with_check: |
| `/api/role/:id` | `DELETE` |  | :alien: |
| `/api/role/:id` | `GET` |  | :alien: |
| `/api/role/:id` | `PATCH` |  | :ballot_box_with_check: |
| `/api/role/:id` | `PUT` |  | :alien: |
| `/api/role` | `GET` |  | :ballot_box_with_check: |
| `/api/role` | `POST` |  | :alien: |

# Tenant

| Route | Method | Description | Used? |
| ----- | ------ | ----------- | :---: |
| `/api/tenant/:id` | `DELETE` |  | :alien: |
| `/api/tenant/:id` | `GET` |  | :alien: |
| `/api/tenant/:id` | `PATCH` |  | :alien: |
| `/api/tenant/:id` | `PUT` |  | :alien: |
| `/api/tenant/query` | `GET` |  | :alien: |
| `/api/tenant` | `GET` |  | :ballot_box_with_check: |
| `/api/tenant` | `POST` |  | :alien: |

# User

| Route | Method | Description | Used? |
| ----- | ------ | ----------- | :---: |
| `/api/user/:id` | `DELETE` |  | :ballot_box_with_check: |
| `/api/user/:id` | `GET` |  | :alien: |
| `/api/user/:id` | `PATCH` |  | :ballot_box_with_check: |
| `/api/user/:id` | `PUT` |  | :alien: |
| `/api/user/bulkaction` | `PATCH` |  | :alien: |
| `/api/user/bulkaction` | `PUT` |  | :alien: |
| `/api/user/invite` | `POST` |  | :ballot_box_with_check: |
| `/api/user/me` | `GET` |  | :ballot_box_with_check: |
| `/api/user/me` | `PATCH` |  | :ballot_box_with_check: |
| `/api/user/me` | `PUT` |  | :alien: |
| `/api/user/resetpassword` | `POST` |  | :ballot_box_with_check: |
| `/api/user` | `GET` |  | :ballot_box_with_check: |
| `/api/user` | `POST` |  | :ballot_box_with_check: |

# Miscellaneous

| Route | Method | Description | Used? |
| ----- | ------ | ----------- | :---: |
| `/config/config.json` | `GET` | Retrieves the available **client-side** configuration options (note: this is _not_ a complete list of the options in `config/config.json`) | :ballot_box_with_check: |
| `/lang/:lang` | `GET` | Retrieves the language strings for the specified language code for use in the front-end app. | :ballot_box_with_check: |
| `/poll/:id` | `GET` |  | :alien: |

# Non-API
The below routes serve HTML pages, and should not be handled by the API router (it would be a good idea to include some of these as part of a relevant API response).

| Route | Method | Description | Used? | Notes |
| ----- | ------ | ----------- | :---: | :---: |
| `/` | `GET` | The main entry-point to the application. Renders the index HTML page. | :ballot_box_with_check: |
| `/loading` | `GET` | Renders a loading screen. | :ballot_box_with_check: |
| `/preview/:tenant/:course/*` | `GET` | Renders a course preview | :ballot_box_with_check: | [:anchor:](#preview) |

# Footnotes
| Route | Note |
| ----- | ---- |
| <a name="contentpatch"></a>`/api/content/:type/:id` | Seemingly only used to change component layout (see [editorMenuView.js](https://github.com/adaptlearning/adapt_authoring/blob/master/frontend/src/modules/editor/contentObject/views/editorMenuView.js#L197)). |
| <a name="/preview/:tenant/:course/*"></a>`/api/content/:type/:id` | This URL should be returned as part of an API response rather than piecing it together from the front-end. |