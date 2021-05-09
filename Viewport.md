## Viewport

 ![](https://user-images.githubusercontent.com/4365660/117572801-419cfb00-b0dd-11eb-9117-749a780ef120.png) &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ![](https://user-images.githubusercontent.com/4365660/117572584-42815d00-b0dc-11eb-83df-2c05f89aeec8.gif) 

The dark blue area represents the visible part of the viewport, which size (H<sub>v</sub>) is defined by CSS. The light blue outlets contain rendered but invisible rows because they are out of the viewport. The size of both outlets is defined by the [padding setting](https://dhilt.github.io/ngx-ui-scroll/#/settings#padding) multiplied by the viewport's size (H<sub>v</sub> * padding). White areas above and below are two empty containers emulating the rest of the dataset; their dimensions correspond to virtualized rows that we don’t want to be present in the DOM.




