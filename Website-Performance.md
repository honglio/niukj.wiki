This page is for *planning* how to make the site very fast according to best practices.

## Overview

Web page loading speed is important for multiple reasons:
1. Users themselves are more likely to like the site and spend longer on it if it's fast.
2. Google use page speed as one of their ranking factors

Most websites (90%-99%) either don't care, or don't architect their sites and pages in a way that is fast. Perhaps only 0.01% maximum do it really well. But we will do it really well.

For an interesting overview of what really good means, see this presentation from Paul Irish of Google: https://www.youtube.com/watch?v=E5lZ12Z889k

## Content Delivery Networks (CDN)

CDNs are commonly accepted as a requirement for fast websites, but it takes good planning to use them well. You can even find [examples](https://thethemefoundry.com/blog/why-we-dont-use-a-cdn-spdy-ssl/) of people experiencing CDNs slow down their site rather than speed it up.

### Traditional CDN vs Full-site CDN

Traditionally CDNs were used like this:

1. Get a subdomain from a CDN such as keylocation.akamai.com
2. Optionally, map that to a subdomain, e.g. cdn.keylocation.sg
3. Update HTML to point image sources to the CDN domain rather than keylocation.sg/public

A more modern approach is the "Full site" CDN where you point keylocation.sg to the CDN and the entire site is relayed through the CDN. There are major benefits to this: 

1. We don't need to update the URL for our static files like images
- The CDN can "pull" resources on demand so we don't have to manually upload them
- It's possible (sometimes, not always) to cache HTML too
- The browser needs to make one less DNS lookup (only keylocation.sg and not also cdn.keylocation.sg)

It's not possible to cache html in most cases because if pages use cookies for personalisation then each user might potentially a different page, so therefore CDNs can't server a cached version to other users.

### SPDY

[SPDY](http://en.wikipedia.org/wiki/SPDY) is a fairly new protocol by Google that makes it faster to download multiple files from the same HTTP host. They do this by reusing the same HTTP connection and also compressing the HTTP headers (which normally are not compressed, even if gzip is in use for the body content). You may have seen it mentioned if you read the "CDNs are slow" article linked to earlier.

SPDY only works over SSL, which is totally fine as we only run the site over SSL for other reasons.

Therefore it seems definitely that we need a CDN that supports SPDY, and unfortunately the AWS CDN (Cloudfront) does not yet support it. This leaves:
- Cloudflare
- CDNify
- KeyCDN
- MaxCDN
Important considerations include price (including SSL) and Asia Points of Presence.

### HTML latency

As mentioned above, in most cases HTML won't be cached, so therefore the "round trip time" to get HTML content is actually the path from the browser to CDN to node.js server. I have found when testing keylocation.sg that tools like Google PageSpeed Insights nearly always report high latency or "time to first byte", which seems to be as a result of testing being performed from a location like Europe or USA and the server being used in Singapore. As a result, I plan to locate the website in at least three locations - Singapore (existing), Europe, and USA.

## Website Speed Improvements

The two main parameters for optimising a website are:

1. Reduce the total downloads
- Reduce the number of requests

Due to SPDY though, the second point is less important than it once used to be. In fact, it used to be the recommendation that you concentage *all* JS and CSS files into one JS and one CSS, but nowadays that is not recommended any more (SPDY being one of those reasons). Actually in the last year or two a third parameter for optimisation has drastically risen, and that is:
- Prioritise the order of downloaded content so that the user sees a progressively functional site

Here are the steps we will take:

### Reduce total downloads

This is a pretty easy one - we mostly need to be careful about how many third party libraries we include, especially on "landing pages" such as condo pages or the home page that users are most likely to land on first. Even something like jQuery can add more than a second to the download time, although unfortunately it's pretty hard to avoid. For every Pull Request there's a question asking if this PR increases the size of any components for this very reason. 

Another way to reduce total downloads is to limit the includes for each page to only those that are required! An example would be the graphing or mapping libraries we use. These are pretty big so there's no way we want to include them on every single page. So therefore we need to:
- Avoid excessive bundling/concatenation
- Make sure we don't add any libraries or bundles to a page that won't be used

### Reduce the number of requests

Thanks to SPDY, the overhead per-file is now decreased, but even still you want to reduce the number of separate files per page when you can. We do this two main ways:
- Bundling related JS and CSS into components (e.g. all mapping includes, or ember includes)
- Spriting icons so that we have just one icon file instead of perhaps 20 or more

### Prioritising the download order

Even if a page is "heavy" with downloads, it can still appear fast to the user if the right content is prioritised. For instance, the browser will paint the visible page as soon as HTML for it is parsed and CSS for all visible classes is available. If non-critical CSS and all JS can be deferred until later, then the user can see a styled page and be happy with the speed, even if many things are still downloading in the background. By the time they scroll down, the rest of the page is hopefully downloaded.

#### Loading CSS asynchronously

The best solution today is:
- Embed "critical" CSS (necessary for displaying the first visible screen) in the `<head>`
- Load all other CSS asynchronously using a JS loader

#### Loading JS asynchronously

If we had no dependency requirements (i.e. each JS file was independent and non relied on each other, such as jQuery), then JS files could be loaded 'async' and the browser would not block based on them. However we do have dependencies so we will use a JS "script loader".

### Maximise caching

Making files as cacheable as possible provides multiple advantages, such as:
1. Users who browser to another page should have a copy of most of the JS/CSS already.
2. The CDN can cache all JS/CSS/image files and provide them faster to future users.

If you just take regular files (e.g. "global.css") and set a long expiry then you can have big problems when you update the site - both existing users as well as CDN will have the old global.css cached and won't see the new versions. This can even make the site "break" if the user gets new HTML but old CSS/JS.

To prevent this, we need to modify the filenames of assets to use a unique hash based on its contents. e.g. `global.css` might become `global.jsuw97sjsdf.css` where `jsuw97sjsdf` is calculated based on the *file contents* of global.css. That way, if the contents of global.css don't change then neither will the hash. It also means that we can set an almost infinite expiry on this file so that users and CDNs don't have to download it twice. If the contents change then the HTML will include a reference to a different hashed file name of global.css and then the CDN and browsers know to download the new file.

Doing this manually would be very complicated and time consuming, so we will use or write a tool to do it automatically.