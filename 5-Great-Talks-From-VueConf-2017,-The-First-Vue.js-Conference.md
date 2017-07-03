![](http://vuejsdevelopers.com/images/posts/vue_conf_2017.png)

VueConf 2017, the first official Vue.js conference, took place over the last two days, June 22nd and 23rd.

The event was held in Wrocław (pronouned "vratslaw", from what I can gather), which is a beautiful and historic city in the South-West of Poland. Around 300 people attended including many Polish locals, Europeans from surrounding countries like Germany and Hungary, and a number of adventerous developers from far away countries like the US, India and Australia (me).

<blockquote class="twitter-tweet" data-lang="en"><p lang="en" dir="ltr">Over 300 people are today at <a href="https://twitter.com/hashtag/vueconf2017?src=hash">#vueconf2017</a>! <a href="https://t.co/aLTFTgDmWL">pic.twitter.com/aLTFTgDmWL</a></p>&mdash; VueConf (@VueConf) <a href="https://twitter.com/VueConf/status/877857902320549888">June 22, 2017</a></blockquote>
<script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>

The conference featured a keynote from Vue.js founder Evan You, and variety of interesting talks from Vue.js contributors, experts and advocates.

I think all attendees would agree that each and every talk of the conference was informative and inspirational, but in this article I'll limit myself to just five talks to report on what you missed!

> *Note: this article was originally posted [here on the Vue.js Developers blog](http://vuejsdevelopers.com/2017/06/25/vue-conf-2017/?jsdojo_id=gbw_vcf) on 2017/06/25*

### 1. Evan You - The State of Vue 2017

VueConf 2017 kicked off at 9am with a keynote from Vue.js founder [Evan You](https://twitter.com/youyuxi). His talk recapped the history of Vue, which began as a humble idea for a lightweight UI library way back in 2013. He told of how Vue gained unexpected attention on the front-page of Hacker News, and later a tweet from Laravel creator Taylor Otwell gave the project some serious traction.

<blockquote class="twitter-tweet" data-lang="en"><p lang="en" dir="ltr">Hello from <a href="https://twitter.com/hashtag/vueconf2017?src=hash">#vueconf2017</a> ! <a href="https://t.co/26hTHsMpWE">pic.twitter.com/26hTHsMpWE</a></p>&mdash; Sebastian Ślęczka (@sevastijan_me) <a href="https://twitter.com/sevastijan_me/status/877834323767853056">June 22, 2017</a></blockquote>
<script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>

<!--more-->

Evan then discussed the more recent achievements of Vue, including the success of ecosystem projects like Nuxt.js, and the dizzying heights that Vue itself has reached as the second most-starred JavaScript project on Github of all time, recently surpassing Angular 1.

<blockquote class="twitter-tweet" data-lang="en"><p lang="fr" dir="ltr">Vue.js beat Angular 1.* <a href="https://twitter.com/hashtag/vueconf2017?src=hash">#vueconf2017</a> <a href="https://t.co/WTQD60dJjv">pic.twitter.com/WTQD60dJjv</a></p>&mdash; Tomasz Pawlisiak (@pawlisiak) <a href="https://twitter.com/pawlisiak/status/877789105203011584">June 22, 2017</a></blockquote>
<script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>

His talk then introduced some upcoming features for Vue in version 2.4, including more server-side rendering performance improvements, and support for server-side rendering async components which will allow for better use of Webpack's code splitting features. 

Evan also discussed the state of projects from the Vue ecosystem including the upcoming *vue-test-utils*, an official Vue testing library, and *vue-cli* 3.0 which will introduce template configuration as a dependency, allowing templates be upgradeable.

*FYI I've heard that the talks from VueConf were recorded and will be released on Youtube soon. I'll post about it on [my Twitter](https://twitter.com/anthonygore).*

### 2. Callum Macrae - Accessibility In Single Page Apps

[Callum Macrae](https://twitter.com/callumacrae) is a front end developer at UK company Samknows. His talk centered around an eye-opening demonstration of how screen readers interpret single page apps, highlighting how Vue components often fail to include necessary accessibility features.

<blockquote class="twitter-tweet" data-lang="en"><p lang="en" dir="ltr">Interesting takeaways on accessibility for SPAs <a href="https://twitter.com/callumacrae">@callumacrae</a> <a href="https://twitter.com/VueConf">@VueConf</a> <a href="https://twitter.com/hashtag/vueconf2017?src=hash">#vueconf2017</a> aria-live <a href="https://t.co/afUQHEwSER">pic.twitter.com/afUQHEwSER</a></p>&mdash; Rachelle Ragasa (@rachellejragasa) <a href="https://twitter.com/rachellejragasa/status/877827444706746369">June 22, 2017</a></blockquote>
<script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>

As Callum pointed out, there are many disabled internet users who are blind or have dyslexia, and rely on screen readers to navigate the web. As developers, we can save them a great deal of time and frustration by paying heed to these matters.

He explained how UI components responsible for showing and hiding content on a page, like tabs or modals, are often sources of accessibility problems. If the text is not hidden in a compliant way, the screen reader may read out all the hidden text as well as the shown text, which can be very frustrating and confusing for a disabled user.

Callum also highlighted how essential it is to ensure keyboard inputs can be used to navigate the page including tabbing and arrows or users may simply be unable to use your page. He showed examples of where these improvements could be made in popular Vue.js projects.

> Tip from Callum: the way to get inputs right is not to do it from scratch but to extend the native elements so you get the accessibility functionality.

### 3. Sean Larkin - Code Splitting Patterns In Vue.js

[Sean Larkin](https://twitter.com/TheLarkInn) is a Webpack core team member and contributor to angular-cli, but has recently become a passionate Vue.js advocate. His talk was about the code splitting features of Webpack and how they can easily be utilised in Vue.js apps to improve their loading time. 

As he explained, code splitting allows your app's code to be built into separate files and Webpack will asynchronously load it *after* the inital page load and only then when it's needed. He explained three design patterns for doing this in Vue.js app: by route, by component and by lifecycle event.

> "Vue is the first framework to craft a developer experience with Webpack in mind" - Sean Larkin

Webpack concepts are notoriously difficult to understand, but you wouldn't know it from Sean's talk. He was able to make the topic both highly informative and very entertaining.

<blockquote class="twitter-tweet" data-lang="en"><p lang="en" dir="ltr">Short sum up about how easy code splitting with <a href="https://twitter.com/hashtag/Webpack?src=hash">#Webpack</a>  and <a href="https://twitter.com/hashtag/VueJS?src=hash">#VueJS</a> is. <a href="https://twitter.com/hashtag/vueconf2017?src=hash">#vueconf2017</a>  thx <a href="https://twitter.com/TheLarkInn">@TheLarkInn</a> <a href="https://t.co/Q0LO1UYjUs">pic.twitter.com/Q0LO1UYjUs</a></p>&mdash; Aleksej 🇨🇭 in 🇵🇱 (@aleksejdix) <a href="https://twitter.com/aleksejdix/status/877843334051446784">June 22, 2017</a></blockquote>
<script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>

I found Sean's talk particularly thought-provoking so I'm planning to do a more detailed article which will deep-dive into some of the code splitting concepts Sean discussed. Jump on the [Vue.js Developers newsletter](/newsletter) if you want to be notified about it.

### 4. Blake Newman - PRAs with Vue.js

Just before lunch on day two of the conference, [Blake Newman](https://twitter.com/blakenewman) gave a talk about PRAs: Progressive Realtime Apps. PRAs have all the features of PWAs, like push notifications and offline support, but also include a realtime aspect with technologies like web sockets.

Blake is a core contributor to the Vue.js project and did pioneering work on Vue.js progressive web apps with his former employer Sainsbury's in the UK.

<blockquote class="twitter-tweet" data-lang="en"><p lang="en" dir="ltr">Put your seatbealt on, I see some buzzwords 😅<a href="https://twitter.com/hashtag/vueconf2017?src=hash">#vueconf2017</a> <a href="https://t.co/TCMfDUxmyh">pic.twitter.com/TCMfDUxmyh</a></p>&mdash; Matej Nemček ☯ 巨头 (@yangWao) <a href="https://twitter.com/yangWao/status/878208133377609728">June 23, 2017</a></blockquote>
<script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>

Blake explained how in a regular PWA, offline support is achieved by using a service worker to cache HTTP requests from the app, while the user is still connected to the internet. These cached requests can be restored when the user is offline again, allowing them to access resources and still see meaningful state in their app.

But realtime PWAs have an intrinsic problem: service workers can't intercept web socket messages, and thus cannot be directly cached. Blake demonstrated a clever solution where the web sockets would only be used to let the site know new data was available, and the site would use regular HTTP to request the data, making the realtime data cacheable by the service worker.

### 5. Sarah Drasner - Animating Vue

The last speaker on the VueConf 2017 schedule was [Sarah Drasner](https://twitter.com/sarah_edo). Sarah is an expert with SVG animation, a published author, and has consulted for companies like IBM and Microsoft.

Her talk began by making the case for animation on the web. She explained how animation can give a seamless flow to a user's experience that will increase engagement, and how animation can help reduce the anxieties experienced from latency.

<blockquote class="twitter-tweet" data-lang="en"><p lang="en" dir="ltr">Finally <a href="https://twitter.com/sarah_edo">@sarah_edo</a> on stage <a href="https://twitter.com/VueConf">@VueConf</a> telling about animations with <a href="https://twitter.com/vuejs">@vuejs</a> <br>Awesome stuff. <a href="https://twitter.com/hashtag/VueConf2017?src=hash">#VueConf2017</a> <a href="https://t.co/wpORPdSHHz">pic.twitter.com/wpORPdSHHz</a></p>&mdash; codebryo (@Codebryo) <a href="https://twitter.com/Codebryo/status/878263125082087424">June 23, 2017</a></blockquote>
<script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>

Sarah believes Vue.js is an ideal framework for web animation. Firstly, there's the in-built `transition` component which gives developers hooks into UI element lifecycles that can provide detailed triggers for animation events. 

There are also Vue's *custom directives* which can house complex style implementations for animation, thus keeping templates clean and organised.

Sarah's talk was highly visual and she showed many examples of animations that were both extremely creative and technically impressive. Her talk was a great finish to an awesome conference!

## Other highlights of VueConf 2017

### A special VueConf brew

The organisers of the event, Wrocław web development agency [Monterail](https://twitter.com/monterail), did a great job of making the conference attendees feel welcome in their beautiful city. They even brewed beer for the occassion!

<blockquote class="twitter-tweet" data-lang="en"><p lang="en" dir="ltr">That&#39;s a nice surprise!! <a href="https://twitter.com/hashtag/vueconf2017?src=hash">#vueconf2017</a> Thank you <a href="https://twitter.com/monterail">@monterail</a> ! The pale ale is delicious! <a href="https://t.co/vL6445Tbxb">pic.twitter.com/vL6445Tbxb</a></p>&mdash; Valentin Vieriu (@valentinvieriu) <a href="https://twitter.com/valentinvieriu/status/877916822934347777">June 22, 2017</a></blockquote>
<script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>

### Plenty of Vue puns

<blockquote class="twitter-tweet" data-lang="en"><p lang="en" dir="ltr">Puns aplenty <a href="https://twitter.com/VueConf">@VueConf</a> :) <a href="https://twitter.com/hashtag/vueconf2017?src=hash">#vueconf2017</a> <a href="https://t.co/hciCtntNMr">pic.twitter.com/hciCtntNMr</a></p>&mdash; Kamen Bundev (@bundyo) <a href="https://twitter.com/bundyo/status/877886152103120896">June 22, 2017</a></blockquote>
<script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>

<blockquote class="twitter-tweet" data-lang="en"><p lang="en" dir="ltr">At <a href="https://twitter.com/VueConf">@VueConf</a> we hace vuehito instead of mohito 🍸 <a href="https://t.co/bNuP3jGCnW">pic.twitter.com/bNuP3jGCnW</a></p>&mdash; Ed (@posva) <a href="https://twitter.com/posva/status/877953580677726209">June 22, 2017</a></blockquote>
<script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>

### This guy's Vue beard

<blockquote class="twitter-tweet" data-lang="en"><p lang="en" dir="ltr">Despite having I&#39;m pretty sure the only  Vue.js themed beard at <a href="https://twitter.com/VueConf">@VueConf</a>, I still didn&#39;t manage to walk away with a shirt :( <a href="https://twitter.com/hashtag/vueconf2017?src=hash">#vueconf2017</a> <a href="https://t.co/9e8Wma83hr">pic.twitter.com/9e8Wma83hr</a></p>&mdash; Nathan Chere (@nathanchere) <a href="https://twitter.com/nathanchere/status/878309753465819137">June 23, 2017</a></blockquote>
<script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>

> *Get the latest Vue.js articles, tutorials and cool projects in your inbox with the [Vue.js Developers Newsletter](http://vuejsdevelopers.com/newsletter/?jsdojo_id=gbw_vcf)*