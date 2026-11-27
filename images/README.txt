JointNexa — jointnexa-co.vercel.app
Images this folder must contain before the site goes live
=========================================================

The HTML references exactly twelve files by name. Drop your own files in
with these names and nothing else needs editing.

  jointnexa-hero.webp                  hero, inside the arch at the top
  jointnexa-2-bottles-guarantee.webp   price card, 2 bottles        (#cost)
  jointnexa-3-bottles-guarantee.webp   price card, 3 bottles        (#cost)
  jointnexa-6-bottles-guarantee.webp   price card, 6 bottles        (#cost)
  jointnexa-bonus-1.webp               The Ageless Brain & Body Protocol  (#extras)
  jointnexa-bonus-2.webp               Forgotten Tonics From Your Kitchen (#extras)
  jointnexa-bonus-3.webp               Forgotten Remedies From Your Backyard (#extras)
  jointnexa-guarantee.webp             money-back seal              (#promise)
  jointnexa-review-1.webp              customer screenshot 1        (#whatpeoplesay)
  jointnexa-review-2.webp              customer screenshot 2        (#whatpeoplesay)
  jointnexa-review-3.webp              customer screenshot 3        (#whatpeoplesay)
  favicon.png                          tab icon and manifest icon

The hero also appears a second time further down the page, in the section
that explains what is in the bottle. It is the same file, loaded once.


Shape and size
--------------

Any shape works. Each slot caps the WIDTH and lets the height follow the
file's own proportions, so a tall bottle shot renders tall and a wide
screenshot renders wide. Nothing is ever cropped, stretched or boxed in
with empty bands on the sides.

The width caps, so you know what the files will be scaled down to:

  hero                 368 px wide at most
  price cards          176 px
  bonus guides         176 px
  guarantee seal       320 px
  review screenshots   336 px

Supply them at roughly twice those widths so they stay sharp on a retina
screen — around 700 px wide for the review shots, 800 px for the hero.
Bigger than that is wasted bytes.

The width and height written into each <img> tag hold the slot open while
the file downloads, which is what keeps the layout from jumping. They do
not have to match your file exactly; if your shapes are very different
from the tags, update the two numbers in the tag to match and the page
will reserve exactly the right space.


Format
------

.webp keeps the page fast. To convert:

  cwebp -q 82 bottle.png -o jointnexa-hero.webp

The favicon stays a .png. A transparent background suits the hero best,
because it sits on the arch's teal gradient.
