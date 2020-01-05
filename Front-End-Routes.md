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

`/users/:username`
* `/reviews`
  * `ReviewIndex`
    * `ReviewIndexItem`
* `/favorites`
  * `FavoriteIndex`
    * `FavoriteIndexItem`
* `/Following`
  * `FollowingIndex`
    * `FollowingIndexItem`



`/bakeries`
* `BakerySearch`
  * `BakeryMap`
  * `BakeryIndex`
    * `BakeryIndexItem`

`/bakeries/:bakerySlug`
* BakeryHeader
* ProductIndex
  * ProductIndexItem
* `/deals`
  * Deals
    * DealDescription
* `/reviews`
  * BakeryReviews

`/deals`
* `DealIndex`
  * `DealIndexItem`

`/news`
* `NewsIndex`
  * `NewsIndexItem`

