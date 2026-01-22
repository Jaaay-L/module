import EventUtil from "../utils/EventUtil";
// import { LogEx } from "../utils/LogEx";
import { ADSpot, ADType } from "./PlatformEnum";
import { BuildSetting } from "./BuildSetting";
import { PlatformBaseSDK } from "./PlatformBaseSDK";
import { SwSdk } from "../../Sw/SwSdk";
import { AdPosition } from "../../Sw/PlaySetting";
import { SwSdkInitListener } from "./crossAd/SwSdk/SwSdkInitListener"
import { EventList } from "../utils/EventList";
import ShuShuReportManager, { ShuShuReportSpot } from "./report/ShuShuReportManager";
import { OtherGamesModel } from "../config/OtherGamesModel";
import { Config } from "../utils/Config";
import { UserModel } from "../model/UserModel";

/** Android原生平台的SDK处理类
 *  如果需要某个平台专门处理，请继承后重写相关代码
 */
export class AndoridSDK extends PlatformBaseSDK {
    protected isInit = false;

    /** 防止二次请求激励视频 */
    private rewardPlaying: boolean = false;

    /** 激励视频 */
    private rewardAdCaller: any = null;
    private rewardCallback: Function = null;

    /** 防止二次请求插屏视频 */
    private insertPlaying: boolean = false;

    /** 插屏视频 */
    private insertAdCaller: any = null;
    private insertCallback: Function = null;

    public curAdSpot: string;//当前激励视频广告店

    public Init(channelConfig: cc.JsonAsset, adConfig: cc.JsonAsset): void {
        super.Init(channelConfig, adConfig);
        //TODO 暂时传GOOGLE。因为后期可能有其他的渠道也属于安卓渠道
        super.PraseConfig("GOOGLE", channelConfig);
        if (cc.sys.platform != cc.sys.ANDROID) return;

        let self = this;
        //事件处理回调
        cc.sdk.eventCallBack = (funcName: string, params: string) => {
            console.log("原生 回调 eventCallBack ：" + funcName + " == " + params);
            switch (funcName) {
                case "setLanguage":
                    self.setLanguage(params);
                    break;
            }
        };

        if (!BuildSetting.Instance.isAdSuccess) {
            //初始化合作方 SDK
            SwSdk.Instance().init();
            SwSdk.Instance().GameTool.addSwSdkInitListener(new SwSdkInitListener());
        }

        if (!BuildSetting.Instance.isAdSuccess) {
            //告诉Android部分，已经进入游戏
            jsb.reflection.callStaticMethod("com.ad.AdCall", "enterGame", "()V");
        }
        this.isInit = true;
    }

    //#region  广告调用回调部分

    public ShowAd(adSpot: ADSpot, adType: ADType, isFailMap: boolean = false): void {
        if (!this.isInit) {
            console.log("尚未初始化SDK");
            return
        }

        if (this.insertPlaying || this.rewardPlaying) return;
        if (BuildSetting.Instance.isAdSuccess) return;

        // if (UserModel.checkIsNoAD()) {
        //     console.log("已去广告");
        //     return;
        // }

        console.log("原生 === 展示广告 === ", ADType[adType], " ", ADSpot[adSpot]);

        switch (adType) {
            case ADType.BannerStartAD: //横幅
                if (!SwSdk.Instance().GameTool.bannerAdIsReady()) { //没有广告时候返回
                    return;
                }

                ShuShuReportManager.instance.ReportDouble(ShuShuReportSpot.ad_call, {
                    ad_type: "banner"
                })

                SwSdk.Instance().BannerAd.playBannerAd(ADSpot[adSpot], AdPosition.Bottom);
                break;
            case ADType.InsertAD: //插屏
                if (!SwSdk.Instance().GameTool.interstitialAdIsReady()) { //没有广告时候返回
                    return;
                }

                ShuShuReportManager.instance.ReportDouble(ShuShuReportSpot.ad_call, {
                    ad_type: "interstitial"
                })

                SwSdk.Instance().InterstitialAd.playInterstitialAd(ADSpot[adSpot]);
                break;
            case ADType.NativeStartAD: //原生
                if (!SwSdk.Instance().GameTool.nativeAdIsReady()) { //没有广告时候返回
                    return;
                }

                SwSdk.Instance().NativeAd.playNativeAd(ADSpot[adSpot], 120, 650, 600, 500);
                break;
        }
    }

    public HideAd(adSpot: ADSpot, adType: ADType): void {
        if (!this.isInit) {
            console.log("尚未初始化SDK");
            return;
        }

        if (this.insertPlaying || this.rewardPlaying) return;
        if (BuildSetting.Instance.isAdSuccess) return;
        console.log("原生 === 关闭广告 === ", ADType[adType], " ", ADSpot[adSpot])

        switch (adType) {
            case ADType.BannerEndAD: //横幅
                SwSdk.Instance().BannerAd.closeBannerAd()
                break;
            case ADType.NativeEndAD: //原生
                SwSdk.Instance().NativeAd.closeNativeAd()
                break;
        }
    }

    public ShowRewardAd(adSpot: ADSpot, caller: any, callback: Function): void {
        this.rewardAdCaller = caller;
        this.rewardCallback = callback;
        cc.game.pause();

        if (BuildSetting.Instance.isAdSuccess) {
            console.log("激励视频默认成功。");
            if (this.rewardCallback) {
                this.rewardCallback.call(this.rewardAdCaller, true);
                this.rewardCallback = null;
                cc.game.resume();
            }
            return
        }

        if (!this.isInit) {
            console.log("尚未初始化SDK");
            if (this.rewardCallback) {
                this.rewardCallback.call(this.rewardAdCaller, false);
                this.rewardCallback = null;

                cc.game.resume();
            }
            return
        }

        if (this.rewardPlaying) {
            console.log("上一个激励视频尚未回调！");
            return;
        }

        this.rewardPlaying = true;

        console.log("原生 === 展示广告 === ", ADType[ADType.RewardVideoAD], " ", ADSpot[adSpot])

        if (!SwSdk.Instance().GameTool.rewardAdIsReady()) {
            this.rewardPlaying = false;
            EventUtil.emit(EventList.SHOW_TOAST, "暂无广告!\n 请稍后尝试!");
            // EventUtil.emit(EventList.SHOW_TOAST, "RewardAd is not ready!\n Please try again later!");

            if (this.rewardCallback) {
                this.rewardCallback.call(this.rewardAdCaller, false);
                this.rewardCallback = null;
            }

            cc.game.resume();
            return;
        }

        ShuShuReportManager.instance.ReportDouble(ShuShuReportSpot.ad_call, {
            ad_type: "rewarded"
        })

        SwSdk.Instance().RewardAd.playRewardAd(ADSpot[adSpot]);
    }

    //需要回调的插屏广告
    public ShowInsertAD(adSpot: ADSpot, caller: any, callback: Function): void {
        this.insertAdCaller = caller;
        this.insertCallback = callback;

        // if (UserModel.checkIsNoAD()) {
        //     console.log("已去广告，插屏视频默认成功。");
        //     if (this.insertCallback) {
        //         this.insertCallback.call(this.insertAdCaller, true);
        //         this.insertCallback = null;
        //     }
        //     return;
        // }

        if (BuildSetting.Instance.isAdSuccess) {
            console.log("插屏视频默认成功。");
            if (this.insertCallback) {
                this.insertCallback.call(this.insertAdCaller, true);
                this.insertCallback = null;
            }
            return;
        }

        if (!this.isInit) {
            console.log("尚未初始化SDK");
            if (this.insertCallback) {
                this.insertCallback.call(this.insertAdCaller, true);
                this.insertCallback = null;
            }
            return;
        }

        if (this.insertPlaying) {
            console.log("上一个插屏视频尚未回调！");
            return;
        }
        this.insertPlaying = true;

        console.log("原生 === 展示广告 === ", ADType[ADType.InsertAD], " ", ADSpot[adSpot]);

        if (!SwSdk.Instance().GameTool.interstitialAdIsReady()) {
            this.insertPlaying = false;
            if (this.insertCallback) {
                this.insertCallback.call(this.insertAdCaller, true);
                this.insertCallback = null;
            }
            return;
        }

        ShuShuReportManager.instance.ReportDouble(ShuShuReportSpot.ad_call, {
            ad_type: "interstitial"
        })

        SwSdk.Instance().InterstitialAd.playInterstitialAd(ADSpot[adSpot]);
    }

    public onAdShow(adType: ADType, adSpot: String) {
        console.log("原生 === 广告回调 == onAdShow  : " + adType + " " + adSpot);
    }

    public onAdClose(adType: ADType, adSpot: String) {
        console.log("原生 === 广告回调 == onAdClose  : " + adType + " " + adSpot);
        if (adType == ADType.RewardVideoAD) {
            this.rewardPlaying = false;
            cc.game.resume();
        } else if (adType == ADType.InsertAD) {
            this.insertPlaying = false;
            if (this.insertCallback) {
                this.insertCallback.call(this.insertCallback, true);
                this.insertCallback = null;
                return
            }
        }
    }

    public onUserReward(adSpot: String) {
        console.log("原生 === 广告回调 == onUserReward : " + adSpot);
        this.rewardPlaying = false;
        if (this.rewardCallback) {
            this.rewardCallback.call(this.rewardAdCaller, true);
            this.rewardCallback = null;
        }
    }

    public onAdShowFail(adType: ADType, adSpot: String) {
        console.log("原生 === 广告回调 == onAdShowFail : " + adType + " " + adSpot);
        switch (adType) {
            case ADType.RewardVideoAD:
                this.rewardPlaying = false;
                if (this.rewardCallback) {
                    this.rewardCallback.call(this.rewardAdCaller, false);
                    this.rewardCallback = null;
                    return
                }

                cc.game.resume();
                break;
            case ADType.InsertAD:
                this.insertPlaying = false;
                if (this.insertCallback) {
                    this.insertCallback.call(this.insertCallback, false);
                    this.insertCallback = null;
                    return
                }
                break;
        }
    }

    public UpdateFrame(dt: number): void {
        if (!this.isInit) return
    }

    GotoRating(): void {
        if (!this.isInit) return;
        jsb.reflection.callStaticMethod("com.ad.AdCall", "showRating", "()V");
    }

    public setLanguage(params: string) {
        super.setLanguage(params);
        console.log("原生 ======== setLanguage ：" + params);
        this.language = params;
    }
}
