
# Guidelines

Before any larger Zeek release, the development team will make beta versions, or release candidates, available for testing. It's extremely helpful for the developers to receive feedback on these from people who are used to running Zeek, and we appreciate input of any kind. 

Most critical to report are crashes (Zeek should *never* crash) and regressions: please let us know about anything that's unexpectedly changing from previous Zeek versions. This includes Zeek's analysis functionality (e.g., scripts not producing the same results anymore, or logs lacking information), but also general Zeek behavior, in particular noticeable increases in CPU usage or memory. (If you can run and compare a previous release in parallel to a pre-release, with both seeing the same traffic on your network, that's like gold!)

If you can, please also try to test any new or changed functionality called out in the `NEWS` file. If some of that doesn't seem to work for you or you just can't figure out how to make sense of it, please report that as well. Chances are that if you are running into challenges, others will as well. Note that the new version's documentation on docs.zeek.org may still be incomplete when the first release candidates come out. 

In addition, we may also call out specific areas to watch out for with a release, such as functionality that has changed internally and hence incurs a larger risk of regressions. 

Please also let us know if everything works *just fine* for you: active confirmation of deployments going well is just as useful as bug report.

# Reporting Issues

If you are part of our [Testing group](https://github.com/zeek/zeek/wiki/Testing-Group), please use the corresponding channels. Otherwise, please either open tickets in the Zeek issue tracker, or report what you see in the `#development` channel on Slack. Don't be shy: anything is helpful when we're testing prerelease versions. 