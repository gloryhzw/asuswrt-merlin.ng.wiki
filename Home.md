[Issues]
1. rcu stalls will cause system time reset to year 1970 and then u cant login webui
2. after 1. ntp will eat one core 100%

For 1 and 2, its very easy to happen even at the latest asus FW.

[Workaround] enable CONFIG_RCU_BOOST

3. Random reboot (root cause TBD know but I did enable ramoops already)


[Optimization]
1. remove the asd eating CPU https://www.snbforums.com/threads/what-is-asd-process.76242/page-5#post-817885
