在OBS Studio嵌入日期和時間的方法

OBS Studio: A HTML page for showing current date and time in the video

# 概要 Synopsis

這代碼是為了在OBS Studio中嵌入現在的日期和時間而寫的。而且不需要安裝其他軟件或插件即可使用，只需要OBS Studio和原生的Browser Source輸入。

A script for OBS Studio (https://obsproject.com/) to embed a current date and timestamp. No other software and plugins are needed. Just OBS Studio and the built-in Browser Source input.

具體用法請參看這短片, For usage, please see this video: **https://youtu.be/wVbP8GQTLG8**

![image](https://user-images.githubusercontent.com/40131161/160626257-a8dc78e4-8f6a-4883-b872-c01633772498.png)

# 使用方法 Usage

## 素顏 Vanilla

![image](https://user-images.githubusercontent.com/40131161/160628084-0de6f9a0-7873-4885-ac58-7686c7f7e77a.png)

```
https://cdn.rawgit.com/sam0737/a0ee8ca253fc5c84b2aa2ac018f7b8ad/raw/108196e17c2c9d79ff60ed3bf788973ab94da9af/clock.html
```

## 黑底白字 White text

![image](https://user-images.githubusercontent.com/40131161/160627971-b64548e2-96dd-4ecc-b490-345355f8fcc2.png)

```
https://gistcdn.githack.com/sam0737/a0ee8ca253fc5c84b2aa2ac018f7b8ad/raw/94af10ef67d6c7e48295efaa43cdd2847d2fd884/clock.html?style=font: bold 30px monospace; color: white;
```

## 圓角底色 Rounded rectangle

![image](https://user-images.githubusercontent.com/40131161/160627326-8f6c1402-36e6-474b-8227-5fed7a074474.png)

```
https://gistcdn.githack.com/sam0737/a0ee8ca253fc5c84b2aa2ac018f7b8ad/raw/94af10ef67d6c7e48295efaa43cdd2847d2fd884/clock.html?style=font: bold 30px monospace; color: lightgray; display: inline-block; border-radius: 5px; padding: 2px 5px; background-color: rgba(0, 0, 0, 0.5)
```

## 美國日期格式 With US date formatting

![image](https://user-images.githubusercontent.com/40131161/160627828-d21dbb32-fb2b-4c76-865c-5c48341c7bf9.png)

```
https://gistcdn.githack.com/sam0737/a0ee8ca253fc5c84b2aa2ac018f7b8ad/raw/94af10ef67d6c7e48295efaa43cdd2847d2fd884/clock.html?style=font: bold 30px monospace; color: lightgray; display: inline-block; border-radius: 5px; padding: 2px 5px; background-color: rgba(0, 0, 0, 0.5)&format=MMM DD YYYY HH:mm:ss
```

## ISO-8601 日期格式

![image](https://user-images.githubusercontent.com/40131161/160627743-76145d23-ebac-4ef0-a82d-530212e40c28.png)

```
https://rawcdn.githack.com/it9gamelog/it9gamelog/93b623c25322d0f24ad438592ea3580eb741bd59/obs-clock/clock.html?format=YYYY-MM-DDTkk:mm:ss%2B08:00&style=font-size: 30px; font-family: Courier New; font-weight: bold; color: lightgray; display: inline-block; border-radius: 5px; padding: 2px 5px; background-color: rgba(0, 0, 0, 0.5);
```

## 小時 Hour Only

![image](https://user-images.githubusercontent.com/40131161/160631719-959a6fa9-d2d9-4081-b9f7-ef4a01398abd.png)

```
https://rawcdn.githack.com/it9gamelog/it9gamelog/93b623c25322d0f24ad438592ea3580eb741bd59/obs-clock/clock.html?format=kk:mm:ss&style=font-size: 30px; font-family: Courier New; font-weight: bold; color: lightgray; display: inline-block; border-radius: 5px; padding: 2px 5px; background-color: rgba(0, 0, 0, 0.5)
```

# 参數 Parameters

* `style`: 控制輸出樣式 to manipulate the style of the output element
* `bodyStyle`: 控制body樣式 to manipulate the style of the body element
* `format`: 控制日期格式 to control the date format. 語法請看 For the syntax please see, https://momentjs.com/docs/#/displaying/format/

# 授權 License

本軟體以MIT License方式開源授權。

This software is licensed under the MIT License.