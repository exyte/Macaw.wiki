This tutorial shows how to render SVG file in iOS with the Macaw library with zero lines of code.

<img src="https://2.downloader.disk.yandex.ru/disk/258b9409334e414f248f3d985187f1caf8a1815051226d9ba6f8637fc23ecd21/5836d441/cr0wZTBcQkIUhioxV_24z51KwbiAz5HeA2hLxkGpYoJShhFw4Cyl0lxzhnjQpjhZGtze4GDOHC9K6HAkQ6m2pA%3D%3D?uid=0&filename=tiger.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&fsize=214148&hid=0a1defa647c9c4e2118c9766c7111951&media_type=image&tknv=v2&etag=3210d090461118fd62a57b09a5b11645" width="600">

## SVGView

The simplest way to render SVG file is to use `SVGView`.

* Drop `View` from 'Object Library'
* Select `SVGView` class as a view class
* Specify SVG file name to render

`SVGView` class is available since `v0.8.0`. For lower versions you could use [SVGParser](https://github.com/exyte/Macaw/blob/master/Source/svg/SVGParser.swift) directly.

<img src="https://4.downloader.disk.yandex.ru/disk/6bd84278dba70ccf5e9d5165ecdebaec4f56042eee905d596ca50ac303014262/5836d50c/cr0wZTBcQkIUhioxV_24zwdp_TE-A3GoRYv4tb4SQakgUhhdvYD2PJA2uUrpoURZM9KmEbNp2CFDBIIxy7sIKw%3D%3D?uid=0&filename=xcode.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&fsize=339739&hid=ef2be52844bef66c5e90b66289c3baef&media_type=image&tknv=v2&etag=5e740b92a9f2af0b7c077af92136968c" width="600">

## Content Mode

SVGView supports all default [content mods](https://developer.apple.com/reference/uikit/uiview/1622619-contentmode).

<img src="https://4.downloader.disk.yandex.ru/disk/8ab0384adb7a64f4ca89f082369bd39083b0e8530bba3108e8e08ffb1fc2d125/5836c0e5/cr0wZTBcQkIUhioxV_24zweRUBKxL7Q3XN6QQUjEddHz2Fi3QlIdzQjjaSb_pqqC14sSmrCdzM6cRTJo3i09EA%3D%3D?uid=0&filename=contentMode.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&fsize=172486&hid=c91a59e27afb9f760de1500b9e812df6&media_type=image&tknv=v2&etag=ceed3778736ed1a6851824c4aee2386c" width="800">
