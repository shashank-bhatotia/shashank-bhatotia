## I'm Shashank

I build Rails and React Native apps. I fixed React Native too.

I'm a full-stack product engineer at BigBinary, where I've worked since October 2019. I scope products with clients, build them, ship them to both app stores and keep them running.

### The React Native fix

An Android crash had been open since May 2023. If you left a screen mid-animation, React Native could look for a node that was already gone, and throw. My fix was merged in two days and shipped in 0.87.

[How I found it](https://shashank-bhatotia.github.io/posts/teardown-race.html), with a replay of the race. Or read the [pull request](https://github.com/react/react-native/pull/57298) and the [issue](https://github.com/react/react-native/issues/37267).

I also have an open fix for [react-native-app-auth](https://github.com/FormidableLabs/react-native-app-auth/pull/1125). An iOS login broke because a JavaScript `null` arrives in Objective-C as `NSNull`, which reads as true.

### What I work on

**[Aligned Showings](https://www.alignedshowings.net)** is a US home-showing platform with more than 6 million approved showings. I lead mobile, build the Rails APIs behind it and review the backend team's pull requests.

**[Lovewick](https://lovewick.com)** is an app that reports 350,000 couples, rated 4.8 on the App Store. I own the whole stack: iOS, Android, the Rails backend and everything that keeps it running.

**[Neeto](https://www.neeto.com/)** is BigBinary's own SaaS suite. I work on its React Native apps, and on [neeto-ui](https://github.com/bigbinary/neeto-ui).

Earlier: a UK women's health app that I owned end to end (Trtle), and a Y Combinator-backed fashion startup (Riya Collective, W20).

### Stack

Ruby on Rails, PostgreSQL, Redis, Sidekiq, OpenSearch, React Native, JavaScript, Redux, Jest, Heroku, Firebase, Sentry

I use AI tools every day, and I treat what they write like a pull request from a stranger.

[Work](https://shashank-bhatotia.github.io/work.html) / [Resume](https://shashank-bhatotia.github.io/shashank-bhatotia-resume.pdf) / [LinkedIn](https://www.linkedin.com/in/shashank-bhatotia/) / [Email](mailto:shashankbhatotia@gmail.com)
