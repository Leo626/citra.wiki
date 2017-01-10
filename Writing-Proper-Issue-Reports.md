Issue reports help communicate issues/regressions to developers and is important that they are properly documented.

A proper issue report should:

- Title the report using the format: Name of game - Description of issue.
- State the the commit hash (the alphanumeric in the title bar) of the nightly build used. For example, if the title bar says `Citra | HEAD-c18cb1b1`, then the commit hash would be `c18cb1b1`. Please don’t report issues from Bleeding Edge and unofficial builds.
- Detail the issue in game and describe how it can be reproduced. Sometimes you may need to provide a save file preferably saved close to the issue in the game.
- State what settings the issue occurs with: Hardware Renderer, CPU JIT, Shader JIT, Scaled Resolution, etc.
- Provide the full log. To dump the full log on Windows, right click while holding Shift and select `Open command window here`  within the folder with citra-qt.exe and enter `citra-qt 2>log.txt`.
- Provide a [stack trace](https://github.com/Leo626/citra/wiki/Creating-a-stack-trace) for crashes.
- Provide a screenshot or video for graphical issues and in some cases, an apitrace.
- Bisect the issue and find the bad commit for regressions. Test each nightly builds until you find the one that started the regression. You can also find the specific commit, using `git bisect`.
- Report only one issue. Please don’t group different issues in the same issue report. If you’ve found a different issue in the same game, then open another issue report for it.