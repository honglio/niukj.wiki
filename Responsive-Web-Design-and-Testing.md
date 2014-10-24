### Overview

It's mandatory that new features look and function well across all screen sizes. It may be allowable to have a temporary solution which looks good on large screens and "OK" on small/medium, but it's definitely no allowable to add any frontend code which makes any screen look worse than before.

### Multi-device/resolution Testing

Any development which changes something visually *must* be checked by the developer using real devices or a responsive layout emulator (some links below).

Any develop which changes any UI interaction (e.g. clicking, hover, select boxes, etc) *must* be checked on a real device, or using [[Mobile Emulation|Mobile Emulation]].

The ideal is to test any new front-end display or functionality using a large screen (laptop or computer), a tablet (e.g. iPad or Android) at both portrait and landscape, and a smartphone (iPhone or Android) also at portrait and landscape. Also, use of iPhone will be very common so it's mandatory to test at that resolution regardless.

You can easily test with your own phone or tablet by:
1. Check the IP address of your host PC (e.g. your Windows, Linux or Mac computer - not Vagrant). Example: it could be 192.168.0.32
2. On your phone or tablet - assuming it's on the same network/wifi - navigate to http://192.168.0.32:3000
3. If your IP address doesn't change often, you can bookmark it on your phone and tablet for quick access

An alternative - but not substitute - to real devices is to simply view the webpage at different resolutions. An example extension for most browsers is "Window Resizer". Or you can Google for sites which display sites at different resolutions, such as http://www.viewlike.us/

A better website for seeing different mobile/tablet device displays is http://www.responsinator.com

The best way to emulate real devices though is documented [[here|Mobile Emulation]].

### Submitting Pull Requests

For frontend/UI changes, you should capture then attach or link to screenshots for large, medium and small sizes. At a minimum, iPhone and iPad portrait plus large screen must be shown.