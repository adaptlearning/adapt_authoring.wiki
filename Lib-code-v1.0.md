## App
| Attribute | Type | Description |
| --------- | :--: | ----------- |
| options | Object |  |
| moduleReady | Function |  |
| waitForModule | Function |  |
| on |Function  |  |
| emit | Function |  |
| preloadConstants | Object |  |
| ERRORS | Object |  |
| head | Function |  |
| post | Function |  |
| get | Function |  |
| put | Function |  |
| patch | Function |  |
| delete | Function |  |
| use | Function |  |
| _preloadModules | Array |  |
| preloadModule | Function |  |
| modulePreloadEventHandler | Function |  |
| preload | Function |  |
| clientErrorHandler | Function |  |
| createServer | Function |  |
| startServer | Function |  |
| restartServer | Function |  |
| run | Function |  |
| mailer | Class instance |  |
| polyglot | Class instance |  |
| getServerURL | Function |  |
| ModulePreloader | Class instance |  |
| assetmanager | Class instance |  |

## AssetManager
| Attribute | Type | Description |
| --------- | :--: | ----------- |
| preload | Function |  |
| preloadHandle | Function |  |
| hasPermission | Function |  |
| createAsset | Function |  |
| retrieveAsset | Function |  |
| updateAsset | Function |  |
| destroyAsset | Function |  |
| trashAsset | Function |  |
| restoreAsset | Function |  |
| postAsset | Function |  |
| putAsset | Function |  |
| queryAssets | Function |  |
| getAsset | Function |  |
| serveAsset | Function |  |
| assetThumb | Function |  |
| serveSharedAsset | Function |  |
| deleteAsset | Function |  |
| trashAssetByID | Function |  |
| restoreAssetByID | Function |  |

## Auth
| Attribute | Type | Description |
| --------- | :--: | ----------- |
| errors | Object |  |
| AuthPlugin | Class instance |  |
| hashPassword | Function |  |
| validatePassword | Function |  |
| createToken | Function |  |
| session | Function |  |
| initialize | Function |  |
| preload | Function |  |
| getAuthPlugin | Function |  |
| getAvailableAuthPluginsSync | Function |  |
| loadAuthPlugins | Function |  |

## AuthPlugin
| Attribute | Type | Description |
| --------- | :--: | ----------- |
| init | Function |  |
| authenticate | Function |  |
| getLoginHtml | Function |  |
| disavow | Function |  |
| internalRegisterUser | Function |  |
| resetPassword | Function |  |
| internalUpdatePassword | Function |  |
| generateResetToken | Function |  |
| internalGenerateResetToken | Function |  |
| isTenantEnabled | Function |  |