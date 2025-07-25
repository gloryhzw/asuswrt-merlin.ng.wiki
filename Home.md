[Issues]
1. rcu stalls will cause system time reset to year 1970 and then u cant login webui
2. after 1. ntp will eat one core 100%
3. Random reboot (root cause TBD know, ramoops not working, blkoops cant catch it...)

For 1 and 2, its very easy to happen even at the latest ASUS FW. Maybe both are related. Once RCU stall (issue 1)
happens, the system date is reset to year 1970, and then ntpd will hang on syncing the time (issue 2).

* [Solution 1] enable CONFIG_RCU_BOOST and some other rcu related config
* [Solution 2] killall ntpd
* [Workaround 3] move congested 5GHz to clean DFS ch64, when the band is clean, be92u perf is ok

[Optimization]
1. remove the asd eating CPU https://www.snbforums.com/threads/what-is-asd-process.76242/page-5#post-817885

[Power Consumption]
idle: 9W from wall