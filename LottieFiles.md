# Table of contents

- [What is Lottiefiles?](#what-is-lottiefiles-)
- [What is a Lottie?](#what-is-a-lottie-)
- [How do you use Lottie?](#how-do-you-use-lottie-)
- [Why did we use Lottie?](#why-did-we-use-lottie-)
- [How did we use Lottie in React?](#how-did-we-use-lottie-in-react-)
- [Sources](#sources)

# What is Lottiefiles?

LottieFiles is a website and online library that provides a collection of animations in the Lottie format. The Lottie format was developed by Airbnb and is now maintained by the open-source community. LottieFiles lets you create, edit, test and "ship" a Lottie in a very easy way.

# What is a Lottie?

According to the [website](https://lottiefiles.com/), " a Lottie is an open-source animation file format that’s tiny, high quality, scriptable,
interactive, and can be manipulated at runtime".

A Lottie is a JSON-based animation file format which you can you use on any platform. They're small files that can work on any device. Since they're SVG animations, they can scale really well without having pixelation issues.

A Lottie animation can be created in any design tool, like Figma or AfterEffects and use the Lottie plugin to export these kinds of animations as a Lottie.

# How do you use Lottie?

I'll quickly explain here on how to use Lottie in your project. This can also be read on the [LottieFiles website](https://lottiefiles.com/blog/working-with-lottie/how-to-add-lottie-animation-in-web-page-html).

1. Add the following script tag for the LottieFiles web player component into the section of your HTML: `<script src="https://unpkg.com/@lottiefiles/lottie-player@latest/dist/lottie-player.js"></script>`

2. Get the URL of the animation. This can be a self-made JSON file that's in your working directory or a public URL from the LottieFiles website.

3. Add the `<lottie-player>` element into your HTML, pointing to the URL of the animation, for example: `<lottie-player src="<URL HERE>" background="transparent"  speed="1"  style="width: 300px; height: 300px;" loop controls autoplay></lottie-player>`

# Why did we use Lottie?

We used Lottie, because we wanted to animations to our design. This is so that it's more "statisfying" for the user to use our product. Here below you can see the different kinds of animations we wanted to use in our product. The animations have been made with AfterEffects.

1. Animation for a driving car

[[/images/lottie1.png]]

2. Animation for popping the bubble when a "bubble" or mail has been removed

[[/images/lottie3.png]]

3. Animation for confetti when deleting a mail

[[/images/lottie2.png]]

4. Lastly we also have a loading animation.

Since my screen loads too quick, I wasn't able to make a screenshot, but it's just some circle going round & round in the middle of the screen.

# How did we use Lottie in React?

This is one example of how we used Lottie in React components:

```

import loading from "./loading.json";
import { Player } from "@lottiefiles/react-lottie-player";

function LoadingAnimation() {
  return (
    <>
      <div className="mx-auto my-auto pb-3">
        <Player src={loading} className="player" loop autoplay />
      </div>
    </>
  );
}
export default LoadingAnimation;


```

When this animation needs to play, it's returned into the specified function.

# Sources

- https://lottiefiles.com/
