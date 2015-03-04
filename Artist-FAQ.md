
# Stuvio Artist FAQ

- [Stuvio Artist FAQ](#stuvio-artist-faq)
  - [Overview](#overview)
    - [What is Stuvio](#what-is-stuvio)
    - [Nomenclature](#nomenclature)
    - [How does it work](#how-does-it-work)
      - [Realtime browser-based generators](#realtime-browser-based-generators)
      - [Non-realtime](#non-realtime)
      - [Editions](#editions)
      - [Art Mining](#art-mining)
  - [FAQs](#faqs)
    - [How do I develop a generator?](#how-do-i-develop-a-generator)
    - [What languages and frameworks are supported?](#what-languages-and-frameworks-are-supported)
    - [Can I use an existing application I've written?](#can-i-use-an-existing-application-ive-written)
    - [Where are orders printed?](#where-are-orders-printed)
    - [How much money will I make on a print?](#how-much-money-will-i-make-on-a-print)
    - [When and how do I get paid?](#when-and-how-do-i-get-paid)
    - [So how much should I charge for a print?](#so-how-much-should-i-charge-for-a-print)
    - [Can I change the price of a print once my generator is live?](#can-i-change-the-price-of-a-print-once-my-generator-is-live)
    - [Which countries do you ship to?](#which-countries-do-you-ship-to)
    - [Is my source code public?](#is-my-source-code-public)
    - [Do I still own the rights to my work?](#do-i-still-own-the-rights-to-my-work)
    - [Can I still sell prints from my generator elsewhere?](#can-i-still-sell-prints-from-my-generator-elsewhere)
    - [Will I have creative control over what I put on Stuvio?](#will-i-have-creative-control-over-what-i-put-on-stuvio)
    - [When are you launching?](#when-are-you-launching)
    - [When do I need to have my generator ready?](#when-do-i-need-to-have-my-generator-ready)

## Overview

### What is Stuvio

Stuvio is a new platform that enables artists working in the generative space to sell on-demand, unique art prints to consumers. It allows buyers to interact with generative works in order to create images that are personal and unique instances of the artist's vision and to buy gallery quality prints of the results.

### Nomenclature

In this guide, we will refer to the generative art applications as __generators__, the creators of these applications are of course the __artists__ and a __customer__ is someone who interacts with a generator in order to purchase prints of the output.

### How does it work

Affordable art is becoming increasingly popular and in particular art that is original or part of a limited edition set, rather than simply being a replica print. Generative art is a perfect compliment for this demand since each output from a generative system can be original whilst costing much less to produce (for an individual instance) than a traditional original artwork. Many artists creating generative work currently sell editions of their work as prints, though they are often limited to selling duplicates of a particular configuration or state of their generative application because of cost and logistics. There are notable exceptions to this, such as the [Written Images](http://writtenimages.net/) project, however Stuvio aims to build a larger scale and ongoing practice and community based around the idea of on-demand, one-off unique prints, with an added element of (tastefully constrained) customization.

The Stuvio model has a number of different threads to it, each of which are designed to cater for the various ways in which artists work, the tools they use and the conceptual needs of a particular piece. We'll enumerate these models here.

#### Realtime browser-based generators

Artists working with technologies that can run in a modern browser can deploy generators that are able to produce realtime (or near-realtime) visual feedback to a customer as they interact. Although the generation of an image can be asynchronous (taking longer than one frame to render) the customer is able to see the results of input to the system and the final composition before they order the print.

Currently, Stuvio is designed to work with any generator that can render to an __SVG__, __Canvas 2D__ or __WebGL__ context. This makes it compatible with popular JavaScript frameworks and libraries such as Processing (JS), Paper, Three.js, Two.js, Pixi.js ASM and so on. We are working to support Flash and Unity in the near future.

#### Non-realtime

_(Coming soon)_

If a generator is not able to run in the browser (even via tools such as ASM and NativeClient), or if the artist chooses so; a sample output and selection of inputs are provided to the customer instead of a running application. The customer can configure the generator with these inputs before ordering a print. We plan on adding support for server-side rendering, allowing customers to preview the final output before ordering, although the experience will be fundamentally different to that of a realtime generator.

Many artists work with platforms such as Cinder and OpenFrameworks, or more generally speaking lower level languages that render via graphics APIs like OpenGL. Our plan is to provide ways of interacting with these via a browser, either by using ASM / NativeClient where possible or via a roundtrip to the server where instances of the generator are running in order to produce a preview image.

However, moving forward we will be working on a native (desktop and mobile) Stuvio application that can embed these generators and provide much more responsive interactions with them, while integrating with the Stuvio ordering and printing pipeline.

#### Editions

_(Coming soon)_

Editions are limited runs of a generator in order to produce an intentional scarcity. The editions model can work with any of the other models and allows customers to purchase works that are not only completely unique (editions of 1) but also part of a family of prints of a limited size. For example, an artist may choose to allow 200 prints to be purchased using a generator before the application is removed and no further prints can be generated.

#### Art Mining

_(Coming soon)_

Some artists may choose to create generators that use genetic programming (based on evolutionary algorithms), or allow for an indefinitely increasing complexity as a generator runs. For such works, Stuvio will offer a unique model whereby a customer can bid any amount of money (above a minimum) in order to commission evolutionary generations or more generally speaking, CPU cycles. Thus, a £1000 output will have a higher inherant value than a £100 output, since it will have taken longer to generate, cost more money (server time) to produce and contain a higher degree of complexity / sophistication.

__As with all other models__, prints will ship with some extra materials (that can be determined by the artist) detailing the unique aspects of the print they now own; such as the settings, generation time, the probability of existance and so on. The aim being to enhance the customer's understanding and appreciation of the system used to create the work and the individuality of their particular print.

## FAQs

### How do I develop a generator?

We aim to make the process of developing for the Stuvio platform as frictionless as possible and so encourage you to develop generators in whatever way you would normally create your generative applications. For [supported languages and frameworks](#what-languages-and-frameworks-are-supported) there are simply a few integration points required so that our web application can talk to your generator and so that you can take advantage of the automatically generated UI that allows customers to interact with your work.

We provide a [sandbox](https://github.com/stuvio/sandbox) for this, which includes documentation and examples to get you started, as well as providing you with feedback if anything isn't working as it should. You may even choose to develop directly in the sandbox, a process which we hope will actually be preferable given it's simplicity.

Please refer to the [sandbox repository](https://github.com/stuvio/sandbox) for more information.

### What languages and frameworks are supported?

For the initial launch, we are choosing to focus on browser based generators. Since we had to prioritize, we chose to lead with this model since the immediate visual feedback it provides will help to illustrate the main concept behind Stuvio and introduce those who are perhaps unfamiliar with generative art to how these systems can work and the excitement of participating in the creation of a unique artwork.

Therefore, as outlined in the [realtime model overview](#realtime-browser-based-generators) any JavaScript based applications that render to SVG, Canvas 2D or WebGL are supported. This includes libraries and frameworks such as ProcessingJS, PaperJS, Three.js, Two.js, Pixi.js and so on.

Turning an existing application into a generator for Stuvio should be simple and you can refer to the [Sandbox examples and documentation](https://github.com/stuvio/sandbox) for a detailed explanation and code on this front.

### Can I use an existing application I've written?

Yes, definitely! As long as it uses one of the [currently supported technologies](#what-languages-and-frameworks-are-supported), code can easily be tweaked to work within the Stuvio environment. We provide a [sandbox](https://github.com/stuvio/sandbox) for this, which includes examples and documentation to help you. For more, see [How do I develop a generator?](#how-do-i-develop-a-generator).

### Where are orders printed?

We've partnered with a great print shop in London, which means that we're close by to make sure everything goes smoothly and to ensure that all your prints are perfect before they ship to customers. We will be using only the finest papers and inks - certified archival grade, acid free Hahnemühle FineArt paper. Genuine mould-made, heavy-weight (310gsm) matt finish and perfect for sophisticated, long lasting original prints.

Our plan is to eventually build a global network of trusted printers so that we can reduce overall shipping time, although to begin with it's important to us that we can personally ensure quality and therefor can work alongside the printer to produce the best possible output from the outset.

### How much money will I make on a print?

It's up to you. We want to make this simple and transparent so we've designed a straight forward pricing structure that let's you set your price based on how much profit you want to make for each print. Rather than taking percentages as many galleries do, we simply have a fixed base price for each size of print which includes all manufacturing costs; whatever you want to put on top of that is yours to keep. After you have named your price, we are required to add a small transaction fee to the final cost. This is a fee imposed by out payment partner [Stripe](https://stripe.com/) and allows us to process payments using their secure system.

### When and how do I get paid?

You'll get paid via Paypal on the 1st of the month, with a grace period of 30 days (in case of returns) from each sale you make. We're working on a way for you to track your sales in realtime, but in the meantime will provide you with up to date information manually on a regular basis.

### So how much should I charge for a print?

Again, it's up to you and should reflect the work that's gone into the generator and what you as an artist want to get out of selling your work. Most importantly though, don't undervalue your work! What we're offering the customer is a one-of-a-kind, original and personalized artwork by talented artists in a growing art space, so it's fair to charge more than the average replica design print.

### Can I change the price of a print once my generator is live?
 
Since you're in control of how much profit you make, it's fine if you want to change the price of a print after you've started selling. However it's important to respect any customers who have already bought a print and so therefor we don't recommend dropping the price by any significant amount (unless you wish to promote your generator with a temporarily discounted price.) In general, we would recommend sticking with your original price, unless it is prohibitively expensive and as a consequence attracting no custom. We're happy to work with you when it comes to selecting a price.

### Which countries do you ship to?

We use Royal Mail, first class and so can ship to Europe within 3-5 business days and the rest of the world within 5-7 business days.

### Is my source code public?

For artists creating realtime, browser based generators with JavaScript (or any language that compiles to JavaScript) it is of course not feasible to completely protect source code. That said, for those of you who are concerned with this aspect, we have gone to great lengths to make it as hard as possible for someone committed to the cause to gain access to your source. By not linking directly to source code (which will have been obfuscated to begin with) and adding further layers of key based encryption to it, as well as some other smart tricks - it would take a lot of effort and skill to see any of your source code. We've gone way beyond the conventional techniques for deploying JavaScript applications and hope this will make your work as secure as possible. Many artists are happy for their source code to be visible and even choose to open source their work, but we wanted to have measures in place to accommodate those who would rather keep it a secret. That said, you are of course free to share the source code (see [Do I still own the rights to my work](#do-i-still-own-the-rights-to-my-work)) if you like and have full control over who uses it.

The techniques described above will not apply to non-realtime generators as they become available, since these will be running on our secure servers and therefor even with the right decompiler it would be impossible to gain access to the application.

### Do I still own the rights to my work?

Yes, completely! By selling work on Stuvio you are only allowing us to help you make money from your work and promote yourself as an artist - we don't claim to represent you or have any undue rights to the generator(s) you create, the prints created using them or any of your other work. You retain full rights to the work, are very clearly attributed at all times and can display it elsewhere if you choose to do so.

The only thing we ask is that you let us know if you want to host your generator elsewhere with our UI, since we maintain that portion of the code. A link back to your work on Stuvio in that case would be ideal since it attributes that part of the code to us but more importantly lets you capture sales from interested fans.

Finally, although Stuvio has a unique offering, if others do decide to follow our model and create another on-demand generative art print shop, we hope that you would choose to continue hosting your existing generators exclusively with us in order to maintain their value.

### Can I still sell prints from my generator elsewhere?

Please do - it's your work and so you're free to do anything you like with it. Ultimately, the reason for bringing artists together to sell work is to elevate the value of generative art and to add a unique degree of customization via the platform. With that in mind, we would encourage consistency with regards to selling your work and so if you choose to limit the editions of a generator on Stuvio, it's best not to sell versions of that artwork elsewhere. However, we know that many of you already sell prints and want you to continue reaping the benefits of that as much as possible! If you have prints from particular configurations of a non-limited edition generator that you wish to sell, on Stuvio or otherwise then we encourage you to do so.

### Will I have creative control over what I put on Stuvio?

Yes, 100%; but also we're here to help if you need as we will be accumulating data on what works best on the platform. We're also artists ourselves and will be making our own generators, so are always eager to chat about creative ideas as well as technical aspects whenever you want or need to!

### When are you launching?

Very soon :) We still have a few logistical aspects to finalize and testing to do, but the core services are in place and so now is the perfect time to start building your generators, experimenting with ideas, porting old applications with the help of our [sandbox](https://github.com/stuvio/sandbox) and asking us any questions you need to.

### When do I need to have my generator ready?

If you want to have your generator ready at the initial launch - great - let's work together to make that happen! Our current launch target is some time in April. If you don't think it will be ready before then, that's absolutely fine; in fact we want to be releasing new generators on a regular basis and giving each enough breathing room to announce you and your work and bring focus to your particular generator. So there is no rush or deadline and since the project will be ongoing and evolving you can add new generators whenever you like. Just let inspiration take hold whenever it would naturally :)
