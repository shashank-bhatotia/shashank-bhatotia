## I'm Shashank

I build Rails and React Native apps. I fixed React Native too.

I'm a full-stack product engineer at BigBinary, where I've worked since October 2019.

### The React Native fix

An Android crash had been open since May 2023. If you left a screen mid-animation, React Native could look for a node that was already gone, and throw. My fix was merged in two days and shipped in 0.87.

[How I found it](https://shashank-bhatotia.github.io/posts/teardown-race.html), with a replay of the race. Or read the [pull request](https://github.com/react/react-native/pull/57298) and the [issue](https://github.com/react/react-native/issues/37267).

I also have an open fix for [react-native-app-auth](https://github.com/FormidableLabs/react-native-app-auth/pull/1125). An iOS login broke because a JavaScript `null` arrives in Objective-C as `NSNull`, which reads as true.

### What I work on

**[Aligned Showings](https://www.alignedshowings.net)** is how real-estate agents in Arizona, Utah, Oregon, Wisconsin and other US markets book home showings. It passed 6 million approved showings in July 2026. I'm the only mobile developer, and I work on the Rails API too.

**[Lovewick](https://lovewick.com)** is an app for couples, rated 4.8 on the App Store. I'm the only developer: iOS, Android and the Rails backend.

**[Neeto](https://www.neeto.com/)** is BigBinary's own SaaS suite. I work on its React Native apps, and on [neeto-ui](https://github.com/bigbinary/neeto-ui).

### Stack

Ruby on Rails, PostgreSQL, Redis, Sidekiq, OpenSearch, React Native, JavaScript, Redux, Jest

I use AI tools every day, and I treat what they write like a pull request from a stranger.

[Work](https://shashank-bhatotia.github.io/work.html) / [Resume](https://shashank-bhatotia.github.io/shashank-bhatotia-resume.pdf) / [LinkedIn](https://www.linkedin.com/in/shashank-bhatotia/) / [Email](mailto:shashankbhatotia@gmail.com)
