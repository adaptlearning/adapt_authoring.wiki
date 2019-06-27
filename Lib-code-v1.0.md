<details>
<summary>AdaptOutput (OutputPlugin subclass)</summary>
<div>
publish (function) <br>
importsource (function) <br>
export (function) <br>
</div>
</details>

<details>
<summary>App</summary>
<div>
options (Object) <br>
moduleReady (Function) <br>
waitForModule (Function) <br>
on Function)  <br>
emit (Function) <br>
preloadConstants (Object) <br>
ERRORS (Object) <br>
head (Function) <br>
post (Function) <br>
get (Function) <br>
put (Function) <br>
patch (Function) <br>
delete (Function) <br>
use (Function) <br>
_preloadModules (Array) <br>
preloadModule (Function) <br>
modulePreloadEventHandler (Function) <br>
preload (Function) <br>
clientErrorHandler (Function) <br>
createServer (Function) <br>
startServer (Function) <br>
restartServer (Function) <br>
run (Function) <br>
mailer (Class) instance <br>
polyglot (Class) instance <br>
getServerURL (Function) <br>
ModulePreloader (Class instance)  <br>
assetmanager (Class instance) <br>
</div>
</details>

<details>
<summary>AssetManager</summary>
<div>
preload (Function) <br>
preloadHandle (Function) <br>
hasPermission (Function) <br>
createAsset (Function) <br>
retrieveAsset (Function) <br>
updateAsset (Function) <br>
destroyAsset (Function) <br>
trashAsset (Function) <br>
restoreAsset (Function) <br>
postAsset (Function) <br>
putAsset (Function) <br>
queryAssets (Function) <br>
getAsset (Function) <br>
serveAsset (Function) <br>
assetThumb (Function) <br>
serveSharedAsset (Function) <br>
deleteAsset (Function) <br>
trashAssetByID (Function) <br>
restoreAssetByID (Function) <br>
</div>
</details>

<details>
<summary>Auth</summary>
<div>
errors (Object) <br>
AuthPlugin (Class instance) <br>
hashPassword (Function) <br>
validatePassword (Function) <br>
createToken (Function) <br>
session (Function) <br>
initialize (Function) <br>
preload (Function) <br>
getAuthPlugin (Function) <br>
getAvailableAuthPluginsSync (Function) <br>
loadAuthPlugins (Function) <br>
</div>
</details>

<details>
<summary>AuthPlugin</summary>
<div>
init (Function) <br/>
authenticate (Function) <br/>
getLoginHtml (Function) <br/>
disavow (Function) <br/>
internalRegisterUser (Function) <br/>
resetPassword (Function) <br/>
internalUpdatePassword (Function) <br/>
generateResetToken (Function) <br/>
internalGenerateResetToken (Function) <br/>
isTenantEnabled (Function) <br/>
</div>
</details>

<details>
<summary>BowerManager</summary>
<div>
extractPackageInfo (function) <br>
installPlugin (function) <br>
installLatestCompatibleVersion (function) <br>
importPackage (function) <br>
</div>
</details>

<details>
<summary>Configuration</summary>
<div>
serverRoot (string) <br>
tempDir (string) <br>
configFile (string) <br>
conf (object) <br>
mconf (object) <br>
load (function) <br>
setConfig (function) <br>
getConfig (function) <br>
getAllClientSideConfigs (function) <br>
setModuleConfig (function) <br>
getModuleConfig (function) <br>
preload (function) <br>
</div>
</details>

<details>
<summary>ContentManager</summary>
<div>
_contentTypes (object) <br> 
_contentHooks (object) <br> 
_contentSchemas (object) <br> 
addContentHook (function) <br> 
processContentHooks (function) <br> 
loadContentPlugins (function) <br> 
getContentPlugin (function) <br> 
setupRoutes (function) <br> 
addContentSchema (function) <br> 
onDatabaseCreated (function) <br> 
create (function) <br> 
retrieve (function) <br> 
update (function) <br> 
destroy (function) <br> 
</div>
</details>

<details>
<summary>ContentPlugin</summary>
<div>
getModelName (function)
getChildType (function) <br> 
getSchemaPath (function) <br> 
onDatabaseCreated (function) <br> 
hasPermission (function) <br> 
create (function) <br> 
retrieve (function) <br> 
update (function) <br> 
destroy (function) <br> 
iterateSiblings (function) <br> 
destroyChildren (function) <br> 
</div>
</details>

<details>
<summary>Database (class)</summary>
<div>
connect (function) <br>
disconnect (function) <br>
isStale (function) <br>
isValidIdentifier (function) <br>
loadSchemas (function) <br>
addModel (function) <br>
addSchema (function) <br>
getModel (function) <br>
getModelNames (function) <br>
buildPopulator (function) <br>
buildQuery (function) <br>
create (function) <br>
retrieve (function) <br>
retrieveOne (function) <br>
update (function) <br>
destroy (function) <br>
importSchema (function) <br>
exportResults (function) <br>
</div>
</details>

<details>
<summary>Database (module)</summary>
<div>
addDatabaseHook (function) <br>
getDatabase (function) <br>
checkConnection (function) <br>
resolveSchemaPath (function) <br>
getAvailableDrivers (function) <br>
getAvailableDriversSync (function) <br>
Database (class) <br>
preload (function) <br>
</div>
</details>

<details>
<summary>FileStorage</summary>
<div>
getFileContents (function) <br>
putFileContents (function) <br>
createReadStream (function) <br>
createWriteStream (function) <br>
deleteFile (function) <br>
copyAsset (function) <br>
moveFile (function) <br>
processFileUpload (function) <br>
createDirectory (function) <br>
removeDirectory (function) <br>
getDirectoryListing (function) <br>
getFileStats (function) <br>
</div>
</details>

<details>
<summary>FrameworkHelper</summary>
<div>
cloneFramework (function) <br>
installFramework (function) <br>
</div>
</details>

<details>
<summary>Helpers</summary>
<div>
schemaToObject (function) <br>
grantSuperPermissions (function) <br>
hasCoursePermission (function) <br>
isValidEmail (function) <br>
replaceAll (function) <br>
slugify (function) <br>
cloneObject (function) <br>
</div>
</details>

<details>
<summary>InstallHelpers</summary>
<div>
DEFAULT_SERVER_REPO (string) <br>
DEFAULT_FRAMEWORK_REPO (string) <br>
exit (function) <br>
showSpinner (function) <br>
hideSpinner (function) <br>
getInput (function) <br>
inputHelpers (function) <br>
checkNodeVersion (function) <br>
checkAllDependencies (function) <br>
checkPrimaryDependencies (function) <br>
checkSecondaryDependencies (function) <br>
getInstalledServerVersion (function) <br>
getLatestServerVersion (function) <br>
getInstalledFrameworkVersion (function) <br>
getLatestFrameworkVersion (function) <br>
getInstalledVersions (function) <br>
getLatestVersions (function) <br>
getUpdateData (function) <br>
getMigrationConfig (function) <br>
syncMigrations (function) <br>
installFramework (function) <br>
updateFramework (function) <br>
cloneRepo (function) <br>
updateFrameworkPlugins (function) <br>
updateAuthoring (function) <br>
buildAuthoring (function) <br>
</div>
</details>

<details>
<summary>LocalAuth (Auth subclass)</summary>
<div>
init (function) <br>
verifyUser (function) <br>
authenticate (function) <br>
disavow (function) <br>
internalRegisterUser (function) <br>
resetPassword (function) <br>
internalResetPassword (function) <br>
generateResetToken (function) <br>
internalGenerateResetToken (function) <br>
</div>
</details>

<details>
<summary>LocalFS (FileStorage subclass)</summary>
<div>
dataRoot (string) <br>
resolvePath (function) <br>
getRelativePath (function) <br>
getFileContents (function) <br>
putFileContents (function) <br>
createWriteStream (function) <br>
createReadStream (function) <br>
deleteFile (function) <br>
moveFile (function) <br>
processFileUpload (function) <br>
createDirectory (function) <br>
removeDirectory (function) <br>
getDirectoryListing (function) <br>
getFileStats (function) <br>
copyAsset (function) <br>
createThumbnail (function) <br>
inspectFile (function) <br>
</div>
</details>

<details>
<summary>Logger</summary>
<div>
logger (class instance) <br>
add (function) <br>
level (function) <br>
clear (function) <br>
log (function) <br>
query (function) <br>
on (function) <br>
once (function) <br>
init (function) <br>
</div>
</details>

<details>
<summary>Mailer</summary>
<div>
testConnection (function) <br>
send (function) <br>
</div>
</details>

<details>
<summary>Mongoose (Database subclass)</summary>
<div>
connect (function) <br>
disconnect (function) <br>
isStale (function) <br>
isValidIdentifier (function) <br>
loadSchemas (function) <br>
buildPopulator (function) <br>
buildQuery (function) <br>
create (function) <br>
retrieve (function) <br>
retrieveOne (function) <br>
update (function) <br>
destroy (function) <br>
addSchema (function) <br>
importSchema (function) <br>
exportResults (function) <br>
getModel (function) <br>
getModelNames (function) <br>
</div>
</details>

<details>
<summary>OutputManager</summary>
<div>
_outputTypes (Object) <br>
getOutputPlugin (function) <br>
setupRoutes (function) <br>
preview (function) <br>
publish (function) <br>
</div>
</details>

<details>
<summary>OutputPlugin</summary>
<div>
getCourseJSON (function) <br>
sanitizeCourseJSON (function) <br>
generateIncludesForCourse (function) <br>
generateIncludesForConfig (function) <br>
addPluginWithDependencies (function) <br>
getUpdatedIncludePlugins (function) <br>
writeCourseJSON (function) <br>
buildFlagExists (function) <br>
clearBuildFlag (function) <br>
applyTheme (function) <br>
writeThemeVariables (function) <br>
writeCustomStyle (function) <br>
writeCourseAssets (function) <br>
applyMenu (function) <br>
preview (function) <br>
publish (function) <br>
export (function) <br>
escapeQuotes (function) <br>
</div>
</details>

<details>
<summary>Permissions</summary>
<div>
ignoreRoute (function) <br>
shouldIgnore (function) <br>
getValidEffects (function) <br>
getActionType (function) <br>
buildResourceString (function) <br>
createPolicy (function) <br>
updatePolicy (function) <br>
getPolicy (function) <br>
getPolicies (function) <br>
addStatement (function) <br>
hasPermission (function) <br>
getUserPolicyStatements (function) <br>
clearPolicies (function) <br>
policyChecker (function) <br>
getUserPermissions (function) <br>
</div>
</details>

<details>
<summary>PluginManager</summary>
<div>
getPluginTypes (function) <br>
getInstalledPlugins (function) <br>
getPlugins (function) <br>
getPlugin (function) <br>
isUpgradeRequired (function) <br>
installPlugin (function) <br>
uninstallPlugin (function) <br>
isInstalled (function) <br>
testPluginState (function) <br>
dependenciesInstalled (function) <br>
</div>
</details>

<details>
<summary>Rest</summary>
<div>
app (object) <br>
init (function) <br>
processRouteQueue (function) <br>
put (function) <br>
patch (function) <br>
get (function) <br>
post (function) <br>
delete (function) <br>
</div>
</details>

<details>
<summary>RoleManager</summary>
<div>
RoleNames (object) <br>
errors (object) <br>
createRole (function) <br>
retrieveRoles (function) <br>
retrieveRole (function) <br>
updateRole (function) <br>
destroyRole (function) <br>
assignRole (function) <br>
assignRoleByName (function) <br>
assignDefaultRoles (function) <br>
unassignRole (function) <br>
installDefaultRoles (function) <br>
syncDefaultRoles (function) <br>
init (function) <br>
</div>
</details>

<details>
<summary>Router</summary>
<div>
options (object) <br>
init (function) <br>
</div>
</details>

<details>
<summary>TenantManager</summary>
<div>
errors (object) <br>
preload (function) <br>
preloadHandle (function) <br>
createTenantFilesystem (function) <br>
createTenant (function) <br>
retrieveTenants (function) <br>
retrieveTenant (function) <br>
updateTenant (function) <br>
destroyTenant (function) <br>
deleteTenant (function) <br>
deleteTenantFilesystem (function) <br>
getDatabaseConfig (function) <br>
</div>
</details>

<details>
<summary>UserManager</summary>
<div>
errors (object) <br>
hasPermission (function) <br>
createNewUser (function) <br>
findOrCreateUser (function) <br>
createUser (function) <br>
retrieveUsers (function) <br>
retrieveUser (function) <br>
updateUser (function) <br>
setUserActive (function) <br>
handleUserCoursesOnDelete (function) <br>
deleteUser (function) <br>
getCurrentUser (function) <br>
setSessionVariable (function) <br>
getSessionVariable (function) <br>
serializeUser (function) <br>
deserializeUser (function) <br>
createUserPasswordReset (function) <br>
retrieveUserPasswordReset (function) <br>
deleteUserPasswordReset (function) <br>
resetUserPassword (function) <br>
logAccess (function) <br>
xHoursAgo (function) <br>
getUserRoles (function) <br>
init (function) <br>
</div>
</details>

<details>
<summary></summary>
<div>
</div>
</details>