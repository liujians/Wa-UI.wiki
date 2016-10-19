button 有三种型号 普通、sm和lg

outline是button的一种背景色透明的展示方式

block的button是占据整行的

![button](https://github.com/liujians/weapp-ui/blob/master/image/show/button.png)

    <view>
    	<view class="title text-center">button</view>
    	<view class="title">button size</view>
    	<view><button class="wa-button wa-button-sm">wa-button-sm</button></view>
    	<view><button class="wa-button">wa-button</button></view>
    	<view><button class="wa-button wa-button-lg">wa-button-lg</button></view>
    	<view class="title">button outline</view>
	    <view><button class="wa-button wa-button-outline">wa-button-outline</button></view>
	    <view class="title">button block</view>
	    <view><button class="wa-button wa-button-block">wa-button-block</button></view>
    </view>


button 有六种颜色可供选择

![button-color](https://github.com/liujians/weapp-ui/blob/master/image/show/button-color.png)


    <view>
	    <view class="title text-center">button-color</view>
	    <view class="title">button color</view>
	    <view><button class="wa-button wa-button-positive">wa-button-positive</button></view>
	    <view><button class="wa-button wa-button-success">wa-button-success</button></view>
	    <view><button class="wa-button wa-button-info">wa-button-info</button></view>
	    <view><button class="wa-button wa-button-warning">wa-button-warning</button></view>
	    <view><button class="wa-button wa-button-danger">wa-button-danger</button></view>
	    <view><button class="wa-button wa-button-dark">wa-button-dark</button></view>
    </view>



关于button放入icon

![button-color](https://github.com/liujians/weapp-ui/blob/master/image/show/button-icon.png)

    <view>
		<view class="title text-center">button</view>
    	<view>
			<button class="wa-button wa-button-sm">
				<text class="icon-right ion-chevron-right"></text>
				wa-button-sm
			</button>
		</view>
    	<view>
			<button class="wa-button">
				<text class="icon-left ion-home"></text>
				wa-button
			</button>
		</view>
    	<view>
			<button class="wa-button wa-button-lg">
				<text class="icon-left ion-home"></text>
				wa-button-lg
			</button>
		</view>
    	<view>
			<button class="wa-button wa-button-positive">
				<text class="icon-left ion-heart"></text>
				wa-button-lg
			</button>
		</view>
    </view>