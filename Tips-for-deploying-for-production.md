If you're planning to deploy a **publicly accessible** instance of the authoring tool for use in production (i.e. one that's available over the internet) there are a few things you should think about to avoid disaster.

_**Note**: none of the below are specific to Adapt or the authoring tool, and should all be familiar features for your resident Node.js/MongoDB sysadmin._

## ⚠️ Security ⚠️
We've put this first, as it should always be at the top of your list of considerations when handling any kind of data, and should not be taken lightly.

**It's important to note that MongoDB in particular has practically no security enabled by default**, so it would be very foolhardy to continue with an install before seeking the advice of an expert (if you don't believe us, read a couple of stories of [extortion](https://krebsonsecurity.com/2017/01/extortionists-wipe-thousands-of-databases-victims-who-pay-up-get-stiffed/) and [ransomware](https://www.computerworld.com/article/3155260/security/ransomware-groups-have-deleted-over-10000-mongodb-databases.html)).

### Use SSL
### Secure the database

## :chart_with_upwards_trend: Performance :chart_with_upwards_trend:
Before you start investing money scaling vertically or horizontally, you'll want to make sure your initial set-up is fully optimised so you can squeeze as much performance out of your hardware as you can. The following are tips you should try before you consider improving your hardware.
### Configure the environment
### Balance the load
#### Database sharding
#### Node.js clustering

## 🔧 Administration 🔧
Once you've got your instance up and running, you'll want to keep it that way. The following tips are related to system administration tasks such as: handling server crashes, error logging and more.
### Use a process manager
### Use an init system