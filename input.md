input目前有两种布局模式

一种层叠 一种同行

![input](https://github.com/liujians/weapp-ui/blob/master/image/show/input.png)


    <view>
      <view class="title text-center">input</view>
      <view class="space">input-icon</view>
      <view class="padding">
    <view class="wa-input-icon">
      <text class="icon-left ion-search placeholder-icon"></text>
      <input class="wa-input" placeholder="Search" value=""/>
    </view>
      </view>
      <view class="space">input-stacked</view>
      <view class="wa-input-stacked">
    <text class="wa-input-label">phoneNumber:</text>
    <input class="wa-input" placeholder="phoneNumber" value=""/>
      </view>
      <view class="space">input-item</view>
      <view class="wa-input-item">
    <text class="wa-input-label">password:</text>
    <input class="wa-input" placeholder="password" value=""/>
      </view>
    </view>