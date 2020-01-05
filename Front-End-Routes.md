Components are rendered under these root components:
* `Root`
  * `App`
  * `NavBar`
  * `MainComponents...`
  * `Footer`

Main Components are rendered under the following routes:

`/`
* `HomeIndex`
  * `Carousel`
  * `BakerySliderIndex`
    * `BakerySliderItem`
  * `DealSliderIndex`
    * `DealSliderItem`

`/bakeries`
* `BakerySearch`
  * `BakeryMap`
  * `BakeryIndex`
    * `BakeryIndexItem`

`/bakeries/:bakerySlug`
* BakeryHeader
* ProductIndex
  * ProductIndexItem
* Deals
  * DealDescription
* BakeryReviews

`/deals`
* `DealIndex`
  * `DealIndexItem`

