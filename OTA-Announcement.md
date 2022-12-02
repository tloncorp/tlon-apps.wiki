Perhaps you've [heard](https://twitter.com/tloncorporation/status/1595231244932960257?cxt=HHwWgsCqjbGXs6MsAAAA) or caught a glimpse of the [preview](https://www.youtube.com/watch?v=3K3D9LGzvBA). We're releasing an update to Landscape. It's significant and it's coming soon. Very soon, in fact.

Since we unveiled the prototype at Assembly, inviting our community to test the alpha and then the beta, we've been focused on polishing Landscape 1 for a network-wide release. Next week, we're making it official.

If you haven't been following along, let's get you up to speed. Over the last year we've devoted much of our efforts toward redesigning and re-engineering our flagship product.

When it launched, Landscape 0 realized the potential of building on Urbit. Rudimentary, but nonetheless functional, the first version of Landscape served as a reliable tool for day-to-day communication and made it possible for developers to ship software directly to users over Urbit.

The next iteration of Landscape delivers a more complete experience. We updated the interface, refining its design, and expanded our suite of apps. Before, everything happened in Groups. Now, there's Talk (and Small Talk, an iOS app). Next, there'll be Notebook and Gallery. 

Separating what used to be channels within Groups into individual apps lays the groundwork for a more composable ecosystem and pioneers new patterns for developers to build apps. 

Remember when software was distributed from one friend to the next on a floppy disk? Landscape doesn't just circumvent [the app store](https://www.coindesk.com/web3/2022/12/01/coinbase-disables-mobile-nft-trading-citing-apples-app-store-policies/), it makes it obsolete, freeing developers from the constraints of running servers and safeguarding user data.

Interoperable gets thrown around a lot to describe communication between apps. On Landscape, because it's built on Urbit, user data moves from app to app seamlessly and without the friction precipitated by today's siloed server infrastructure. 

Talk is a messaging app, much like the current tools we use to chat with friends, but it can also access your channels on Groups, reading and writing data from across two different platforms. Imagine if you could send a message to your DAO's discord from Telegram.

On a granular level, there's a lot to check out in the update. We added threading and reactions to Talk channels. We overhauled the front and back end in favor of a simpler, more efficient system that improves the reliability of notifications and reduces memory pressure.

Finding your friends on the network is a lot easier with nickname search (and autocomplete). You can even start a secret society using our overhauled visibility settings, which adds an extra layer of privacy by hiding your group from on-network searches and makes joining invitation-only.

![](https://d2w9rnfcy7mm78.cloudfront.net/18565982/original_b937c5cf226f03493efb5c170d85a84f.jpg | width=500)

So how soon is soon? Soon enough to fill you in on a few logistical considerations the imminent OTA presents. When we launch, we're going to migrate all data to the new system and tombstone the previous. Once the new system is installed, the old system will no longer be supported.

Most users won't have to do anything to receive the update. If you're hosted, enjoy the ride. If you're self-hosted, you might still be in the clear, but the migration could put memory pressure on your ship, especially for those users who are members of many (150+) groups.

Before we ship the Landscape OTA, we're also releasing a kelvin update. If you're an app developer, you must update your app to declare compatibility with Zuse 417. Review instructions [here](http://releases.tlon.io/urbit-os-2.129). Hosted users and self-hosted users don't need to do anything.

If you're concerned about memory, we recommend upgrading its capacity, which you learn how to do [here](https://github.com/tloncorp/landscape-apps/wiki/Pre-OTA-instructions). While we plan to back everything up, if you're concerned about the stability of your data during migration, you can always do it on your own by following these [instructions](https://github.com/tloncorp/landscape-apps/wiki/Pre-OTA-instructions).

![](https://d2w9rnfcy7mm78.cloudfront.net/18565981/original_8caa52a7278f75675cfcffe33dc99791.jpg | width=500)

The launch OTA will hit ships at different times. As it rolls out across the network, prepare for the possibility of downtime. Still, after thorough testing, we expect this process to run smoothly and relatively quickly.

However, should you run into any issues while the migration is underway or after, our off-network channels will be monitored regularly. Send [an email](mailto:landscape-dev@tlon.io) and someone from the Landscape team will get back to you. Shoot us a DM on [Twitter](https://twitter.com/tloncorporation) and we'll respond promptly.

Our entire team has worked tirelessly to design, engineer, and deploy this update to Landscape. But we couldn't have pulled it off without ~nocsyx-lassul, ~rilfun-lidlen, ~littel-wolfur, ~finned-palmer, ~datder-sonnet, ~hatsuc-dibtux, ~tocref-ripmyr, ~fabled-faster, and ~fallyn-balfus.

We'll give you a heads up the day before we release the OTA and start migration. We can't wait for everyone to enjoy the power of a personal computer that is truly yours.