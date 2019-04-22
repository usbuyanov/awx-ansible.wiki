Rollback yum Updates in RHEL
If you every need to rollback any yum updates you’ve made recently to a system, you can first use this to see your recent update history:
# yum history
Afterwards, if you want to rollback a particular update you made, simply do:
# yum history undo [ID]
It will show you what the rollback entails and will prompt you so don’t worry about accidentally rolling back the wrong update