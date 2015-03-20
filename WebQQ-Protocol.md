# WebQQ Protocol

## request headers

Accept:*/*
Accept-Language:zh-CN,zh;q=0.8,en;q=0.6
Connection:keep-alive
User-Agent:Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Ubuntu Chromium/39.0.2171.65 Chrome/39.0.2171.65 Safari/537.36

Accept-Encoding:gzip, deflate, sdch
Cookie:ts_last=web2.qq.com/; ts_uid=6243126650; pgv_info=ssid=s2984365510; pgv_pvid=3012880862; o_cookie=931793139; ptisp=; RK=+JOLDmT5Wg; ptcz=b6f2e9055aeeebf67993f5a2ebaad79ea948594de7a92a4c2b04fac2d329ddaa; pt2gguin=o0364028813; uin=o0364028813; skey=@kLQdSsGpt; p_uin=o0364028813; p_skey=PtsYAqAGxFSph5cDe20Kf3*CAtLG4-DfaRFmkYrVtek_; pt4_token=7-Hx6zTJB4EU313HUDfpdA__; ptwebqq=b5edf96f7e05483bc378609c6491e15268196d2def0dbdf265fdcc6fff81a9c8
Content-Type:utf-8
Host:s.web2.qq.com
Referer:http://s.web2.qq.com/proxy.html?v=20130916001&callback=1&id=1

Accept-Encoding:gzip, deflate
Content-Type:application/x-www-form-urlencoded
Cookie:ts_uid=6243126650; pgv_info=ssid=s2984365510; pgv_pvid=3012880862; o_cookie=931793139; ptisp=; RK=+JOLDmT5Wg; ptcz=b6f2e9055aeeebf67993f5a2ebaad79ea948594de7a92a4c2b04fac2d329ddaa; pt2gguin=o0364028813; uin=o0364028813; skey=@kLQdSsGpt; p_uin=o0364028813; p_skey=PtsYAqAGxFSph5cDe20Kf3*CAtLG4-DfaRFmkYrVtek_; pt4_token=7-Hx6zTJB4EU313HUDfpdA__; ptwebqq=2ab8808cee902414494efddac57e2663db5d1d95f4a5e65e
Host:d.web2.qq.com
Origin:http://d.web2.qq.com
Referer:http://d.web2.qq.com/proxy.html?v=20130916001&callback=1&id=2

http://pub.idqqimg.com/lib/qqface/32.gif
http://pub.idqqimg.com/lib/qqface/13.gif

## login -1

Accept:text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
Cache-Control:max-age=0
Cookie:pgv_info=ssid=s2581929956; pgv_pvid=4347980617
Referer:http://w.qq.com/

GET https://ui.ptlogin2.qq.com/cgi-bin/login?daid=164&target=self&style=16&mibao_css=m_webqq&appid=501004106&enable_qlogin=0&no_verifyimg=1&s_url=http%3A%2F%2Fw.qq.com%2Fproxy.html&f_url=loginerroralert&strong_login=1&login_state=10&t=20131024001

Set-Cookie:login_param=daid%3D164%26target%3Dself%26style%3D16%26mibao_css%3Dm_webqq%26appid%3D501004106%26enable_qlogin%3D0%26no_verifyimg%3D1%26s_url%3Dhttp%253A%252F%252Fw.qq.com%252Fproxy.html%26f_url%3Dloginerroralert%26strong_login%3D1%26login_state%3D10%26t%3D20131024001; PATH=/; DOMAIN=ui.ptlogin2.qq.com;
Set-Cookie:uikey=63a6f5a26bed7d8b9c41a447776c9ebdc8070cd3ca43db5bb17413b994ea3901; PATH=/; DOMAIN=ptlogin2.qq.com;
Set-Cookie:pt_user_id=10224544981994228449; EXPIRES=Fri, 17-Jan-2025 07:18:57 GMT; PATH=/; DOMAIN=ui.ptlogin2.qq.com;
Set-Cookie:ptui_identifier=000D05E613180F76853712505980F44D9B67502783B4D04029331EAE; PATH=/; DOMAIN=ui.ptlogin2.qq.com;

## check

Cookie:verifysession=h02hd9gHlXfZRVi42QfESLSsnHVnu8j7UMHMHkE3oANp1RO-0FzUWzo-43RDGRI6s7ElbtL8Tv0clNLbvYtnUqvSA**; confirmuin=1934479515; ptvfsession=cf1052c8663c07ebb23a4f8df06d5129ee8da617a5785246238ceb00060b5c8cf51059bb665324a72f7216a9c6fcd1ec; ptisp=; pgv_info=ssid=s7458768200; pgv_pvid=2542602428; uikey=6f0adec50d96f1a06d63db6d1d4c6d1ce3bb862186887fb8d85eae1293f37e14; qrsig=Do7F55xxGd701M0kwO-k7R6-mx0tYkrBcMRoPUc*wsst5X6JQfVnYp6*NWbQP6Y2; chkuin=1934479515
Referer:https://ui.ptlogin2.qq.com/cgi-bin/login?daid=164&target=self&style=16&mibao_css=m_webqq&appid=501004106&enable_qlogin=0&no_verifyimg=1&s_url=http%3A%2F%2Fw.qq.com%2Fproxy.html&f_url=loginerroralert&strong_login=1&login_state=10&t=20131024001

GET https://ssl.ptlogin2.qq.com/check?pt_tea=1&uin=1934479515&appid=501004106&js_ver=10109&js_type=0&login_sig=Hr5gU3cuTeCKinsyESg7XnoaYL*TwxclDHeJQbdol197nlPbIPQPQ*8AR1RuN1-7&u1=http%3A%2F%2Fw.qq.com%2Fproxy.html&r=0.16993327671661973

Set-Cookie:confirmuin=1934479515; PATH=/; DOMAIN=ptlogin2.qq.com;
Set-Cookie:ptvfsession=4c0d51d40c4bb67b28e96de6d38e9eecd7637b9f558cb6d02d6b57669fe88d87613d8702fd75ceabd3ac373d57d8199f; PATH=/; DOMAIN=ptlogin2.qq.com;
Set-Cookie:ptisp=; PATH=/; DOMAIN=qq.com;

ptui_checkVC('0','!IBL','\x00\x00\x00\x00\x73\x4d\xd0\x9b','4c0d51d40c4bb67b28e96de6d38e9eecd7637b9f558cb6d02d6b57669fe88d87613d8702fd75ceabd3ac373d57d8199f','0');

## getimage

Accept:image/webp,*/*;q=0.8
Referer:https://ui.ptlogin2.qq.com/cgi-bin/login?daid=164&target=self&style=16&mibao_css=m_webqq&appid=501004106&enable_qlogin=0&no_verifyimg=1&s_url=http%3A%2F%2Fw.qq.com%2Fproxy.html&f_url=loginerroralert&strong_login=1&login_state=10&t=20131024001

GET https://ssl.captcha.qq.com/getimage?aid=501004106&r=0.13035659305751324&uin=931793139

Set-Cookie:verifysession=h02ZnNtGKxTTttwuHPu9XDiZeEv-DERwlwROBku0AM7MjsLxx5yg1HCq7BRYEWu4tAy0Dr-fgqLMKISOKE5l-cCIA**; PATH=/; DOMAIN=qq.com;

## login 1

Referer:https://ui.ptlogin2.qq.com/cgi-bin/login?daid=164&target=self&style=16&mibao_css=m_webqq&appid=501004106&enable_qlogin=0&no_verifyimg=1&s_url=http%3A%2F%2Fw.qq.com%2Fproxy.html&f_url=loginerroralert&strong_login=1&login_state=10&t=20131024001

GET https://ssl.ptlogin2.qq.com/login?u=931793139&p=v*2wFCwIq1QkRjtZaqjBGNio6muUpTI9*D6YDxLv0JK3lp7ixg17jVGSL86q9V8rrM4yVB205Ut7kAF9zNo*IdcIoQlUbhLSVAY*1uZzhiIJHg3SHhhDUIdzrgqn-gBYQUBv9JsBWjRxQ0Etmyot02Wm4zppwm1gXfTwxQrIRYAUiJtWA0lzQzEh*4EO8-RjHR4Tn8zSL2NFGmSVanOZOA__&verifycode=!IXY&webqq_type=10&remember_uin=1&login2qq=1&aid=501004106&u1=http%3A%2F%2Fw.qq.com%2Fproxy.html%3Flogin2qq%3D1%26webqq_type%3D10&h=1&ptredirect=0&ptlang=2052&daid=164&from_ui=1&pttype=1&dumy=&fp=loginerroralert&action=0-20-410040&mibao_css=m_webqq&t=1&g=1&js_type=0&js_ver=10109&login_sig=Efi2l6vPodHobOwrxFL8Q6T8UTg5obqH13BcdS5u3N46ezVr3RyUHjCDEcQkcIoc&pt_randsalt=0&pt_vcode_v1=0&pt_verifysession_v1=68ad67f30c0d33af6cbf1281702efa41509fe12567e463e58603bd353924b50a986a44fc1bbf8765726a219e38e31591

Set-Cookie:RK=+Lu/7/LNe0; EXPIRES=Fri, 17-Jan-2025 07:25:47 GMT; PATH=/; DOMAIN=qq.com;
Set-Cookie:uin=o0931793139; PATH=/; DOMAIN=qq.com;
Set-Cookie:skey=@yv9OKUAaF; PATH=/; DOMAIN=qq.com;
Set-Cookie:ETK=; PATH=/; DOMAIN=ptlogin2.qq.com;
Set-Cookie:superuin=o0931793139; PATH=/; DOMAIN=ptlogin2.qq.com;
Set-Cookie:superkey=ceSAyuH07*7kx-HLEOGp6X20hzh7OUydyb1YZm62rvk_; PATH=/; DOMAIN=ptlogin2.qq.com; HttpOnly
Set-Cookie:supertoken=329471617; PATH=/; DOMAIN=ptlogin2.qq.com;
Set-Cookie:ptisp=; PATH=/; DOMAIN=qq.com;
Set-Cookie:pt2gguin=o0931793139; EXPIRES=Fri, 02-Jan-2020 00:00:00 GMT; PATH=/; DOMAIN=qq.com;
Set-Cookie:ptuserinfo=e7bbbfe889b2e9ad94e58a9b; PATH=/; DOMAIN=ptlogin2.qq.com;
Set-Cookie:ptnick_931793139=e7bbbfe889b2e9ad94e58a9b; PATH=/; DOMAIN=ptlogin2.qq.com;
Set-Cookie:u_931793139=@yv9OKUAaF:1421738747:1421738747:e7bbbfe889b2e9ad94e58a9b:1; PATH=/;DOMAIN=ptlogin2.qq.com;HttpOnly;
Set-Cookie:ptcz=31303e65161f0bec7d547755cdbbf05348b8c6847847f7a25e415944ad5e14c2; EXPIRES=Fri, 02-Jan-2020 00:00:00 GMT; PATH=/; DOMAIN=qq.com;
Set-Cookie:ptcz=; EXPIRES=Fri, 02-Jan-1970 00:00:00 GMT; PATH=/; DOMAIN=ptlogin2.qq.com;
Set-Cookie:airkey=; EXPIRES=Fri, 02-Jan-1970 00:00:00 GMT; PATH=/; DOMAIN=qq.com;
Set-Cookie:ptwebqq=1098ce28f5d89d5927fccd97d5a1e579dd263d6524cc6ebe08e13bcd34c25d66; PATH=/; DOMAIN=qq.com;

ptuiCB('0','0','http://ptlogin4.web2.qq.com/check_sig?pttype=1&uin=931793139&service=login&nodirect=0&ptsigx=d1908829afb428eb3f14abe61fd9b5285b6e3ad4fc9fbe8634c9a1dc6287aa35819be61c16fdc8caa13962f770373f34d7474bf5f813b8d86b214c5dc30e9173&s_url=http%3A%2F%2Fw.qq.com%2Fproxy.html%3Flogin2qq%3D1%26webqq_type%3D10&f_url=&ptlang=2052&ptredirect=100&aid=501004106&daid=164&j_later=0&low_login_hour=0&regmaster=0&pt_login_type=1&pt_aid=0&pt_aaid=0&pt_light=0','0','登录成功！', '绿色魔力');

## login 2

GET http://ptlogin4.web2.qq.com/check_sig?pttype=1&uin=931793139&service=login&nodirect=0&ptsigx=d1908829afb428eb3f14abe61fd9b5285b6e3ad4fc9fbe8634c9a1dc6287aa35819be61c16fdc8caa13962f770373f34d7474bf5f813b8d86b214c5dc30e9173&s_url=http%3A%2F%2Fw.qq.com%2Fproxy.html%3Flogin2qq%3D1%26webqq_type%3D10&f_url=&ptlang=2052&ptredirect=100&aid=501004106&daid=164&j_later=0&low_login_hour=0&regmaster=0&pt_login_type=1&pt_aid=0&pt_aaid=0&pt_light=0

Set-Cookie:uin=o0931793139; PATH=/; DOMAIN=qq.com;
Set-Cookie:skey=@yv9OKUAaF; PATH=/; DOMAIN=qq.com;
Set-Cookie:pt2gguin=o0931793139; EXPIRES=Fri, 02-Jan-2020 00:00:00 GMT; PATH=/; DOMAIN=qq.com;
Set-Cookie:p_skey=vXBy0sWuX2vxOkN4SdkrDapIIVwCq*RM1c3qY9L27zQ_; PATH=/; DOMAIN=web2.qq.com;
Set-Cookie:pt4_token=ai948u81gzYIhL-QLpYv0A__; PATH=/; DOMAIN=web2.qq.com;
Set-Cookie:p_uin=; EXPIRES=Fri, 02-Jan-1970 00:00:00 GMT; PATH=/; DOMAIN=qq.com;
Set-Cookie:p_skey=; EXPIRES=Fri, 02-Jan-1970 00:00:00 GMT; PATH=/; DOMAIN=qq.com;
Set-Cookie:pt4_token=; EXPIRES=Fri, 02-Jan-1970 00:00:00 GMT; PATH=/; DOMAIN=qq.com;
Set-Cookie:p_uin=o0931793139; PATH=/; DOMAIN=web2.qq.com;

302 http://w.qq.com/proxy.html?login2qq=1&webqq_type=10

## login 3

GET http://s.web2.qq.com/api/getvfwebqq?ptwebqq=bb5fd9085cb5dc831605794889a8774c78ce3cf2abb196a41833b849f0bcc8ca&clientid=53999199&psessionid=&t=1421992219967

{"retcode":0,"result":{"vfwebqq":"de7e04d9cad15262118554f55023a845d3184f81940aeb0feee50dff66c95b3bb434b55d5306d63c"}}

## login 4

Referer:http://d.web2.qq.com/proxy.html?v=20130916001&callback=1&id=2

POST http://d.web2.qq.com/channel/login2

r:{"ptwebqq":"49285fda13df36c4b4a043437a6d20f8627a07d2cf10a903a3fec9f0eefb3883","clientid":53999199,"psessionid":"","status":"online"}

{"retcode":0,"result":{"uin":1934479515,"cip":1876813472,"index":1075,"port":40846,"status":"online","vfwebqq":"f4e2402adc4de1acccf26cdf859a064bfc556c5f3bbcba9d0461eade0ce6e66f610dc49a56cdc054","psessionid":"8368046764001d636f6e6e7365727665725f77656271714031302e3133332e34312e383400000edf00000287016e04009bd04d736d0000000a407335376e5a587843376d00000028f4e2402adc4de1acccf26cdf859a064bfc556c5f3bbcba9d0461eade0ce6e66f610dc49a56cdc054","user_state":0,"f":0}}

## get_user_friends

POST http://s.web2.qq.com/api/get_user_friends2

r:{"vfwebqq":"66850ebddeb8de789c3f4449315b5f4ffe3a008f2f39cbadd3704a1dd53ec4e20c0ff20a55d018eb","hash":"0500010C01515D540006555F000257035B015005050A070703560F51030557010506035609025507525F0204550E09065006575C500D52075C50575702010B0744564A46465A435D135146455647"}

{"retcode":0,"result":{"friends":[{"flag":0,"uin":1087472453,"categories":0},{"flag":0,"uin":3304185756,"categories":0},{"flag":0,"uin":1122170945,"categories":0},{"flag":0,"uin":4183678643,"categories":0},{"flag":0,"uin":2712018376,"categories":0},{"flag":0,"uin":1563707672,"categories":0},{"flag":0,"uin":4023176071,"categories":0},{"flag":0,"uin":557002112,"categories":0},{"flag":0,"uin":2460714906,"categories":0},{"flag":0,"uin":1416319710,"categories":0},{"flag":0,"uin":2440896872,"categories":0},{"flag":0,"uin":1179781632,"categories":0},{"flag":0,"uin":2263535017,"categories":0},{"flag":0,"uin":290022606,"categories":0},{"flag":0,"uin":3278626579,"categories":0},{"flag":0,"uin":3078179644,"categories":0},{"flag":0,"uin":1820289990,"categories":0},{"flag":0,"uin":3472119467,"categories":0},{"flag":0,"uin":3997413869,"categories":0},{"flag":0,"uin":2943796318,"categories":0},{"flag":0,"uin":2410993702,"categories":0},{"flag":0,"uin":763769001,"categories":0},{"flag":0,"uin":951101778,"categories":0},{"flag":0,"uin":3959104552,"categories":0},{"flag":0,"uin":3065464447,"categories":0},{"flag":0,"uin":209361947,"categories":0},{"flag":0,"uin":834912969,"categories":0},{"flag":0,"uin":833175591,"categories":0},{"flag":0,"uin":3358403484,"categories":0}],"marknames":[{"uin":1087472453,"markname":"梁杰熙","type":0},{"uin":3304185756,"markname":"吴锦泰","type":0},{"uin":1122170945,"markname":"陈瑞良","type":0},{"uin":4183678643,"markname":"刘宇健","type":0},{"uin":2712018376,"markname":"郑仕灿","type":0},{"uin":1563707672,"markname":"黄志才","type":0},{"uin":2460714906,"markname":"黎相铭","type":0},{"uin":1179781632,"markname":"何俊彦","type":0},{"uin":2263535017,"markname":"黄锐昌","type":0},{"uin":290022606,"markname":"林龙辉","type":0},{"uin":3278626579,"markname":"谢阳晴","type":0},{"uin":3078179644,"markname":"范永坚","type":0},{"uin":1820289990,"markname":"孙燚林","type":0},{"uin":3472119467,"markname":"谢烨","type":0},{"uin":3997413869,"markname":"李振洪","type":0},{"uin":2943796318,"markname":"潘明杰","type":0},{"uin":2410993702,"markname":"刘伟涛","type":0},{"uin":763769001,"markname":"黄俞铭","type":0},{"uin":951101778,"markname":"黎浩源","type":0},{"uin":3959104552,"markname":"黄伟财","type":0},{"uin":3065464447,"markname":"叶康麒","type":0},{"uin":209361947,"markname":"黎俊华","type":0},{"uin":834912969,"markname":"谢长进","type":0},{"uin":3358403484,"markname":"田纯明","type":0}],"categories":[],"vipinfo":[{"vip_level":0,"u":1087472453,"is_vip":0},{"vip_level":0,"u":3304185756,"is_vip":0},{"vip_level":0,"u":1122170945,"is_vip":0},{"vip_level":0,"u":4183678643,"is_vip":0},{"vip_level":0,"u":2712018376,"is_vip":0},{"vip_level":0,"u":1563707672,"is_vip":0},{"vip_level":0,"u":4023176071,"is_vip":0},{"vip_level":0,"u":557002112,"is_vip":0},{"vip_level":0,"u":2460714906,"is_vip":0},{"vip_level":0,"u":1416319710,"is_vip":0},{"vip_level":0,"u":2440896872,"is_vip":0},{"vip_level":0,"u":1179781632,"is_vip":0},{"vip_level":0,"u":2263535017,"is_vip":0},{"vip_level":0,"u":290022606,"is_vip":0},{"vip_level":0,"u":3278626579,"is_vip":0},{"vip_level":0,"u":3078179644,"is_vip":0},{"vip_level":0,"u":1820289990,"is_vip":0},{"vip_level":6,"u":3472119467,"is_vip":1},{"vip_level":0,"u":3997413869,"is_vip":0},{"vip_level":0,"u":2943796318,"is_vip":0},{"vip_level":0,"u":2410993702,"is_vip":0},{"vip_level":0,"u":763769001,"is_vip":0},{"vip_level":0,"u":951101778,"is_vip":0},{"vip_level":0,"u":3959104552,"is_vip":0},{"vip_level":0,"u":3065464447,"is_vip":0},{"vip_level":0,"u":209361947,"is_vip":0},{"vip_level":0,"u":834912969,"is_vip":0},{"vip_level":0,"u":833175591,"is_vip":0},{"vip_level":0,"u":3358403484,"is_vip":0}],"info":[{"face":147,"flag":8913474,"nick":"熙","uin":1087472453},{"face":75,"flag":13107776,"nick":"好好先森","uin":3304185756},{"face":603,"flag":293601794,"nick":"卡良Isaiah","uin":1122170945},{"face":291,"flag":17302018,"nick":"Θ友￠義.","uin":4183678643},{"face":480,"flag":4719168,"nick":"Mcdull","uin":2712018376},{"face":0,"flag":524866,"nick":"I pray","uin":1563707672},{"face":726,"flag":293601858,"nick":"Dexter","uin":4023176071},{"face":114,"flag":298320386,"nick":" ˊ煷．","uin":557002112},{"face":297,"flag":8913474,"nick":"相铭","uin":2460714906},{"face":0,"flag":67108864,"nick":"","uin":1416319710},{"face":45,"flag":524800,"nick":"策","uin":2440896872},{"face":252,"flag":4194880,"nick":"祈祷","uin":1179781632},{"face":381,"flag":8913474,"nick":"C","uin":2263535017},{"face":0,"flag":294126144,"nick":"阿辉","uin":290022606},{"face":0,"flag":512,"nick":"W\u0026E","uin":3278626579},{"face":525,"flag":4719168,"nick":"shadow","uin":3078179644},{"face":291,"flag":297796160,"nick":"EyesCan\u0027tSee","uin":1820289990},{"face":252,"flag":289407558,"nick":"〞汏笨疍、","uin":3472119467},{"face":603,"flag":16777792,"nick":"八幡","uin":3997413869},{"face":663,"flag":13140546,"nick":"丶硪该醒了~≧▽≦","uin":2943796318},{"face":603,"flag":298320450,"nick":"抉择","uin":2410993702},{"face":555,"flag":524800,"nick":"苏铭","uin":763769001},{"face":600,"flag":293601856,"nick":"Freemen ","uin":951101778},{"face":477,"flag":294126146,"nick":"习惯、等待。","uin":3959104552},{"face":180,"flag":25166338,"nick":"永恒Y流星","uin":3065464447},{"face":522,"flag":8913408,"nick":"◆．驊耔﹏.","uin":209361947},{"face":603,"flag":8421952,"nick":"迷梦","uin":834912969},{"face":147,"flag":512,"nick":"文莎","uin":833175591},{"face":0,"flag":285213184,"nick":"Tiancm","uin":3358403484}]}}

## get_group_name_list

POST http://s.web2.qq.com/api/get_group_name_list_mask2

r:{"vfwebqq":"66850ebddeb8de789c3f4449315b5f4ffe3a008f2f39cbadd3704a1dd53ec4e20c0ff20a55d018eb","hash":"0500010C01515D540006555F000257035B015005050A070703560F51030557010506035609025507525F0204550E09065006575C500D52075C50575702010B0744564A46465A435D135146455647"}

{"retcode":0,"result":{"gmasklist":[],"gnamelist":[{"flag":16778241,"name":"3dobe","gid":2428190587,"code":1233430645},{"flag":16778241,"name":"2013广东Java竞赛交流群","gid":2250139534,"code":3034172521},{"flag":16778241,"name":"Phrief","gid":721172907,"code":3587607090}],"gmarklist":[]}}

## get_group_info

GET http://s.web2.qq.com/api/get_group_info_ext2?gcode=1233430645&vfwebqq=66850ebddeb8de789c3f4449315b5f4ffe3a008f2f39cbadd3704a1dd53ec4e20c0ff20a55d018eb&t=1421736895449

{"retcode":0,"result":{"stats":[{"client_type":1,"uin":4183678643,"stat":30},{"client_type":41,"uin":557002112,"stat":10},{"client_type":1,"uin":2410993702,"stat":30},{"client_type":41,"uin":1934479515,"stat":10}],"minfo":[{"nick":"Θ友￠義.","province":"","gender":"male","uin":4183678643,"country":"","city":""},{"nick":" ˊ煷．","province":"","gender":"male","uin":557002112,"country":"百慕大","city":""},{"nick":"阿辉","province":"","gender":"male","uin":290022606,"country":"","city":""},{"nick":"抉择","province":"广东","gender":"male","uin":2410993702,"country":"中国","city":"江门"},{"nick":"蓝色螃蟹","province":"","gender":"female","uin":1934479515,"country":"百慕大","city":""}],"ginfo":{"face":0,"memo":"good good study , day day up. ","class":10048,"fingermemo":"","code":1233430645,"createtime":1154772863,"flag":16778241,"level":0,"name":"3dobe","gid":2428190587,"owner":4183678643,"members":[{"muin":4183678643,"mflag":0},{"muin":557002112,"mflag":1},{"muin":290022606,"mflag":1},{"muin":2410993702,"mflag":1},{"muin":1934479515,"mflag":1}],"option":2},"cards":[{"muin":290022606,"card":"nomad阿辉"},{"muin":2410993702,"card":"刘伟涛"}],"vipinfo":[{"vip_level":0,"u":4183678643,"is_vip":0},{"vip_level":0,"u":557002112,"is_vip":0},{"vip_level":0,"u":290022606,"is_vip":0},{"vip_level":0,"u":2410993702,"is_vip":0},{"vip_level":0,"u":1934479515,"is_vip":0}]}}

## get_discus_list

GET http://s.web2.qq.com/api/get_discus_list?clientid=53999199&psessionid=8368046764001d636f6e6e7365727665725f77656271714031302e3133332e34312e383400000edf00000287016e04009bd04d736d0000000a407335376e5a587843376d00000028f4e2402adc4de1acccf26cdf859a064bfc556c5f3bbcba9d0461eade0ce6e66f610dc49a56cdc054&vfwebqq=66850ebddeb8de789c3f4449315b5f4ffe3a008f2f39cbadd3704a1dd53ec4e20c0ff20a55d018eb&t=1421736847834

{"retcode":0,"result":{"dnamelist":[]}}

## get_discu_info

GET http://d.web2.qq.com/channel/get_discu_info?did=123737397&vfwebqq=a248ef11786f5f982c2db6f3d17f962038f5db97ded836b2bac8e59003954a838b561d6fcad1a80c&clientid=53999199&psessionid=8368046764001d636f6e6e7365727665725f77656271714031302e3133392e372e313630000030ad00000352016e04008da3b2156d0000000a4073615046654b33344f6d00000028c17361bae7abb1a44b329404910a85118db433f774c1fa2f4673563ce05cef3b21b6b71f1dfa8f5b&t=1421981967958

{"retcode":0,"result":{"info":{"did":123737397,"discu_owner":2288857518,"discu_name":"\u5BA2\u6237\u7AEFscrum\u5C0F\u7EC4","info_seq":124,"mem_list":[{"mem_uin":2288857518,"ruin":56038709},{"mem_uin":4005504487,"ruin":122877410},{"mem_uin":2678203256,"ruin":276787877},{"mem_uin":3501904062,"ruin":281926829},{"mem_uin":3649229038,"ruin":305930477},{"mem_uin":2009622732,"ruin":363868906},{"mem_uin":364028813,"ruin":364028813},{"mem_uin":515622867,"ruin":393893272},{"mem_uin":3069750597,"ruin":496637413},{"mem_uin":530341099,"ruin":593207982},{"mem_uin":1923626858,"ruin":970989053},{"mem_uin":2348809608,"ruin":1012454941},{"mem_uin":1630029876,"ruin":1173699003}]},"mem_status":[{"uin":2288857518,"status":"online","client_type":21},{"uin":364028813,"status":"online","client_type":41},{"uin":515622867,"status":"online","client_type":21},{"uin":3069750597,"status":"online","client_type":21},{"uin":2678203256,"status":"online","client_type":21},{"uin":2009622732,"status":"online","client_type":1},{"uin":3501904062,"status":"online","client_type":1},{"uin":3649229038,"status":"online","client_type":1},{"uin":1923626858,"status":"busy","client_type":1},{"uin":530341099,"status":"online","client_type":21},{"uin":2348809608,"status":"online","client_type":21}],"mem_info":[{"uin":2288857518,"nick":"\u6211\u4E0D\u662Fpower"},{"uin":4005504487,"nick":"\u50BB\u7B11~"},{"uin":2678203256,"nick":"\u4E0D\u6094"},{"uin":3501904062,"nick":"rainweb"},{"uin":3649229038,"nick":"pan"},{"uin":2009622732,"nick":"\u84DD\u8272"},{"uin":364028813,"nick":" \u02CA\u7177\uFF0E"},{"uin":515622867,"nick":"Paulery"},{"uin":3069750597,"nick":"noark9"},{"uin":530341099,"nick":"\u5434\u6C38\u6770"},{"uin":1923626858,"nick":"\u90D1\u516C\u5B50"},{"uin":2348809608,"nick":"\u89C6\u754C"},{"uin":1630029876,"nick":"\u4E2B\u5934"}]}}

## get_online_buddies

GET http://d.web2.qq.com/channel/get_online_buddies2?vfwebqq=66850ebddeb8de789c3f4449315b5f4ffe3a008f2f39cbadd3704a1dd53ec4e20c0ff20a55d018eb&clientid=53999199&psessionid=8368046764001d636f6e6e7365727665725f77656271714031302e3133332e34312e383400000edf00000287016e04009bd04d736d0000000a407335376e5a587843376d00000028f4e2402adc4de1acccf26cdf859a064bfc556c5f3bbcba9d0461eade0ce6e66f610dc49a56cdc054&t=1421736847934

{"retcode":0,"result":[{"uin":4183678643,"status":"away","client_type":1},{"uin":557002112,"status":"online","client_type":41},{"uin":2263535017,"status":"online","client_type":1},{"uin":1820289990,"status":"busy","client_type":1},{"uin":2410993702,"status":"away","client_type":1},{"uin":2440896872,"status":"online","client_type":21},{"uin":3959104552,"status":"online","client_type":1},{"uin":3358403484,"status":"away","client_type":1},{"uin":1087472453,"status":"online","client_type":21},{"uin":4023176071,"status":"online","client_type":1},{"uin":1179781632,"status":"online","client_type":24},{"uin":3078179644,"status":"online","client_type":24},{"uin":951101778,"status":"online","client_type":21},{"uin":2712018376,"status":"online","client_type":1},{"uin":3304185756,"status":"online","client_type":24},{"uin":3997413869,"status":"online","client_type":21},{"uin":2460714906,"status":"online","client_type":24}]}

## get_recent_list

POST http://d.web2.qq.com/channel/get_recent_list2

r:{"vfwebqq":"66850ebddeb8de789c3f4449315b5f4ffe3a008f2f39cbadd3704a1dd53ec4e20c0ff20a55d018eb","clientid":53999199,"psessionid":"8368046764001d636f6e6e7365727665725f77656271714031302e3133332e34312e383400000edf00000287016e04009bd04d736d0000000a407335376e5a587843376d00000028f4e2402adc4de1acccf26cdf859a064bfc556c5f3bbcba9d0461eade0ce6e66f610dc49a56cdc054"}

{"retcode":0,"result":[{"uin":2428190587,"type":1},{"uin":2250139534,"type":1},{"uin":2263535017,"type":0},{"uin":3997413869,"type":0},{"uin":3304185756,"type":0},{"uin":2279680001,"type":0},{"uin":4183678643,"type":0},{"uin":2410993702,"type":0},{"uin":290022606,"type":0},{"uin":1179781632,"type":0},{"uin":833175591,"type":0},{"uin":2440896872,"type":0},{"uin":763769001,"type":0},{"uin":3472119467,"type":0},{"uin":721172907,"type":1},{"uin":3278626579,"type":0},{"uin":3358403484,"type":0},{"uin":834912969,"type":0},{"uin":557002112,"type":0},{"uin":2460714906,"type":0},{"uin":1820289990,"type":0},{"uin":1122170945,"type":0},{"uin":209361947,"type":0},{"uin":3078179644,"type":0},{"uin":3065464447,"type":0},{"uin":3959104552,"type":0},{"uin":3083417099,"type":0},{"uin":951101778,"type":0},{"uin":1087472453,"type":0},{"uin":1563707672,"type":0},{"uin":4023176071,"type":0},{"uin":2943796318,"type":0}]}

## getface

Accept:image/webp,*/*;q=0.8
Cookie:pgv_info=ssid=s2984365510; pgv_pvid=3012880862; o_cookie=931793139; ptisp=; RK=+JOLDmT5Wg; ptcz=b6f2e9055aeeebf67993f5a2ebaad79ea948594de7a92a4c2b04fac2d329ddaa; pt2gguin=o0364028813; uin=o0364028813; skey=@kLQdSsGpt; ptwebqq=b5edf96f7e05483bc378609c6491e15268196d2def0dbdf265fdcc6fff81a9c8
Host:face7.web.qq.com
Referer:http://w.qq.com/

GET http://face5.web.qq.com/cgi/svr/face/getface?cache=1&type=1&f=40&uin=1934479515&t=1421736847&vfwebqq=66850ebddeb8de789c3f4449315b5f4ffe3a008f2f39cbadd3704a1dd53ec4e20c0ff20a55d018eb

200 OK

GET http://face7.web.qq.com/cgi/svr/face/getface?cache=1&type=1&f=40&uin=2830722097&t=1421733670&vfwebqq=bb9ca9a168ff32a2f3df5fa4f88cd493c9b038cc8b100615ca465eb058c6b9a40989d83c10355835

302 http://q4.qlogo.cn/g?b=qq&k=fFzEZtdTbL5dS4AQUzjiaDg&s=41&t=1419066540

## get_single_long_nick

GET http://s.web2.qq.com/api/get_single_long_nick2?tuin=3863805100&vfwebqq=bb9ca9a168ff32a2f3df5fa4f88cd493c9b038cc8b100615ca465eb058c6b9a40989d83c10355835&t=1421734766684

{"retcode":0,"result":[{"uin":3863805100,"lnick":"やはり俺の青春ラブコメはまちがっている"}]}

## get_friend_uin

GET http://s.web2.qq.com/api/get_friend_uin2?tuin=1859535140&type=1&vfwebqq=a248ef11786f5f982c2db6f3d17f962038f5db97ded836b2bac8e59003954a838b561d6fcad1a80c&t=1421981966794

{"retcode":0,"result":{"uiuin":"","account":651632757,"uin":1859535140}}

## get_friend_info

GET http://s.web2.qq.com/api/get_friend_info2?tuin=3863805100&vfwebqq=bb9ca9a168ff32a2f3df5fa4f88cd493c9b038cc8b100615ca465eb058c6b9a40989d83c10355835&clientid=53999199&psessionid=8368046764001d636f6e6e7365727665725f77656271714031302e3133392e372e31363000004dfc00000280016e04008da3b2156d0000000a406b4c516453734770746d000000282364795a7cedefd114274350c1589f8af4ec70c4a5461e100a85d766982eb84da05b17964090bf1c&t=1421734766686

{"retcode":0,"result":{"face":603,"birthday":{"month":1,"year":1990,"day":1},"occupation":"全职","phone":"13428281940","allow":1,"college":"清华小学","uin":3863805100,"constel":12,"blood":0,"homepage":"-","stat":20,"vip_info":0,"country":"中国","city":"","personal":"","nick":"八幡","shengxiao":6,"email":"651632757@qq.com","province":"北京","gender":"male","mobile":"-"}}

## get_self_info

GET http://s.web2.qq.com/api/get_self_info2?t=1421736847835

{"retcode":0,"result":{"birthday":{"month":7,"year":1993,"day":14},"face":591,"phone":"","occupation":"","allow":1,"college":"","uin":1934479515,"blood":0,"constel":6,"lnick":"羡慕嫉妒恨你就说..","vfwebqq":"b58ea08cb1c38821c694ba3e71b7b7faf828fb52cf1cb6928824538cf29e2f34d87274e0e2aa2b88","homepage":"","vip_info":0,"city":"","country":"百慕大","personal":"","shengxiao":10,"nick":"蓝色螃蟹","email":"","province":"","account":1934479515,"gender":"female","mobile":""}}

## send_discu_msg

POST http://d.web2.qq.com/channel/send_discu_msg2

r:{"did":4163216163,"content":"[\"hey\",[\"font\",{\"name\":\"宋体\",\"size\":10,\"style\":[0,0,0],\"color\":\"000000\"}]]","face":591,"clientid":53999199,"msg_id":85180010,"psessionid":"8368046764001d636f6e6e7365727665725f77656271714031302e3133332e34312e3834000038bd0000038e016e04009bd04d736d0000000a40746d6f3037666231706d000000287658ae0854a1c6daede8e58b6ff78bb478cdf44582c879185dc92da5039e1ec9d07e489f2dd545d1"}

{"retcode":0,"result":"ok"}

## send_qun_msg

POST http://d.web2.qq.com/channel/send_qun_msg2

r:{"group_uin":3583029919,"content":"[\"a\",[\"font\",{\"name\":\"宋体\",\"size\":10,\"style\":[0,0,0],\"color\":\"000000\"}]]","face":114,"clientid":53999199,"msg_id":34700001,"psessionid":"8368046764001d636f6e6e7365727665725f77656271714031302e3133392e372e31363000004dfc00000280016e04008da3b2156d0000000a406b4c516453734770746d000000282364795a7cedefd114274350c1589f8af4ec70c4a5461e100a85d766982eb84da05b17964090bf1c"}

{"retcode":0,"result":"ok"}

## send_buddy_msg

POST http://d.web2.qq.com/channel/send_buddy_msg2

r:{"to":3863805100,"content":"[\"在研究这个\",[\"font\",{\"name\":\"宋体\",\"size\":10,\"style\":[0,0,0],\"color\":\"000000\"}]]","face":114,"clientid":53999199,"msg_id":34700004,"psessionid":"8368046764001d636f6e6e7365727665725f77656271714031302e3133392e372e31363000004dfc00000280016e04008da3b2156d0000000a406b4c516453734770746d000000282364795a7cedefd114274350c1589f8af4ec70c4a5461e100a85d766982eb84da05b17964090bf1c"}

{"retcode":0,"result":"ok"}

## poll

POST http://d.web2.qq.com/channel/poll2

r:{"ptwebqq":"b5edf96f7e05483bc378609c6491e15268196d2def0dbdf265fdcc6fff81a9c8","clientid":53999199,"psessionid":"8368046764001d636f6e6e7365727665725f77656271714031302e3133392e372e31363000004dfc00000280016e04008da3b2156d0000000a406b4c516453734770746d000000282364795a7cedefd114274350c1589f8af4ec70c4a5461e100a85d766982eb84da05b17964090bf1c","key":""}

{"retcode":0,"result":[{"poll_type":"buddies_status_change","value":{"uin":2237760718,"status":"offline","client_type":1}}]}

{"retcode":116,"p":"91e7506ce3bbffe7793053efff6e34d916274fc80506df7c"}

{"retcode":0,"result":[{"poll_type":"message","value":{"msg_id":16820,"from_uin":3863805100,"to_uin":364028813,"msg_id2":896122,"msg_type":9,"reply_ip":176756755,"time":1421734955,"content":[["font",{"size":10,"color":"000000","style":[0,0,0],"name":"\u5B8B\u4F53"}],"http://www.cnbeta.com/articles/364059.htm "]}}]}

{"retcode":0,"result":[{"poll_type":"discu_message","value":{"msg_id":22342,"from_uin":10000,"to_uin":364028813,"msg_id2":471745,"msg_type":42,"reply_ip":176498251,"did":123737397,"send_uin":2288857518,"seq":6986,"time":1421981969,"info_seq":124,"content":[["font",{"size":9,"color":"000000","style":[0,0,0],"name":"Helvetica"}],"\u8C8C\u4F3C\u53EF\u4EE5\u51C6\u5907\u5F00\u59CB\u4E86. "]}}]}

{"retcode":0,"result":[{"poll_type":"group_message","value":{"msg_id":15159,"from_uin":3583029919,"to_uin":364028813,"msg_id2":414737,"msg_type":43,"reply_ip":176886372,"group_code":1075172595,"send_uin":2267187449,"seq":138181,"time":1421734961,"info_seq":145947538,"content":[["font",{"size":10,"color":"000000","style":[0,0,0],"name":"\u5FAE\u8F6F\u96C5\u9ED1"}],["cface",{"name":"{450BB9AE-7B9A-1B64-6C43-016D767AE241}.gif","file_id":2829202082,"key":"                ","server":"123.151.47.110:80"}]," "]}}]}

{"retcode":0,"result":[{"poll_type":"group_message","value":{"msg_id":9801,"from_uin":3583029919,"to_uin":364028813,"msg_id2":543952,"msg_type":43,"reply_ip":176886352,"group_code":1075172595,"send_uin":236659548,"seq":138183,"time":1421734988,"info_seq":145947538,"content":[["font",{"size":12,"color":"000000","style":[0,0,0],"name":"\u4EFF\u5B8B"}],"\u6C42\u68D2\u6253 "]}}]}

{"retcode":0,"result":[{"poll_type":"group_message","value":{"msg_id":50824,"from_uin":2428190587,"to_uin":1934479515,"msg_id2":318237,"msg_type":43,"reply_ip":176884847,"group_code":1233430645,"send_uin":557002112,"seq":8749,"time":1421318946,"info_seq":28420507,"content":[["font",{"size":10,"color":"000000","style":[0,0,0],"name":"\u5FAE\u8F6F\u96C5\u9ED1"}],"\u55EF \u6211\u73B0\u5728\u5DEE1\u5206 \u4E0B\u5B66\u671F\u8FD8\u5F97\u8865\u8865\u3002\u3002 "]}},{"poll_type":"group_message","value":{"msg_id":50823,"from_uin":2428190587,"to_uin":1934479515,"msg_id2":318236,"msg_type":43,"reply_ip":176884847,"group_code":1233430645,"send_uin":2410993702,"seq":8748,"time":1421310939,"info_seq":28420507,"content":[["font",{"size":12,"color":"000000","style":[0,0,0],"name":"\u4EFF\u5B8B"}],"\u4E0A\u5B66\u671F\u6302\u7684\u4E86\uFF1F "]}},{"poll_type":"group_message","value":{"msg_id":50822,"from_uin":2428190587,"to_uin":1934479515,"msg_id2":318235,"msg_type":43,"reply_ip":176884847,"group_code":1233430645,"send_uin":557002112,"seq":8747,"time":1421310886,"info_seq":28420507,"content":[["font",{"size":10,"color":"000000","style":[0,0,0],"name":"\u5FAE\u8F6F\u96C5\u9ED1"}],"\u60B2\u5267 "]}},{"poll_type":"group_message","value":{"msg_id":50821,"from_uin":2428190587,"to_uin":1934479515,"msg_id2":318234,"msg_type":43,"reply_ip":176884847,"group_code":1233430645,"send_uin":557002112,"seq":8746,"time":1421310883,"info_seq":28420507,"content":[["font",{"size":10,"color":"000000","style":[0,0,0],"name":"\u5FAE\u8F6F\u96C5\u9ED1"}],"\u8DDF\u73ED\u91CD\u4FEE \u4E0B\u5B66\u671F\u3002\u3002\u3002 "]}},{"poll_type":"group_message","value":{"msg_id":50817,"from_uin":2428190587,"to_uin":1934479515,"msg_id2":318233,"msg_type":43,"reply_ip":176884847,"group_code":1233430645,"send_uin":2410993702,"seq":8742,"time":1421218414,"info_seq":28420507,"content":[["font",{"size":12,"color":"000000","style":[0,0,0],"name":"\u4EFF\u5B8B"}],"\u8DDF\u73ED\u91CD\u4FEE\u662F\u8DDF\u7740\u6539\u8BFE\u7A0B\u4E0B\u4E00\u6B21\u5F00\u8BFE\u7684\u65F6\u5019\u91CD\u4FEE\uFF0C\r\u5355\u72EC\u91CD\u4FEE\u5C31\u4E0D\u77E5\u9053\u4E86 "]}},{"poll_type":"group_message","value":{"msg_id":50829,"from_uin":2428190587,"to_uin":1934479515,"msg_id2":318232,"msg_type":43,"reply_ip":176884847,"group_code":1233430645,"send_uin":557002112,"seq":8734,"time":1420356692,"info_seq":28420507,"content":[["font",{"size":10,"color":"000000","style":[0,0,0],"name":"\u5FAE\u8F6F\u96C5\u9ED1"}],"\u6709\u7A7A\u6211\u628Agithub\u4E0A\u9762\u90A3\u4E2A\u52A0\u4E0A\u622A\u56FE\u5565\u7684 \u53C8\u662F\u4E00\u4E2A\u6D3B\u751F\u751F\u9879\u76EE\u5C65\u5386\u4E86 "]}},{"poll_type":"group_message","value":{"msg_id":50818,"from_uin":2428190587,"to_uin":1934479515,"msg_id2":318231,"msg_type":43,"reply_ip":176884847,"group_code":1233430645,"send_uin":557002112,"seq":8743,"time":1421218714,"info_seq":28420507,"content":[["font",{"size":10,"color":"000000","style":[0,0,0],"name":"\u5FAE\u8F6F\u96C5\u9ED1"}],"\u54E6 \u6211\u521A\u4E24\u4E2A\u90FD\u7533\u8BF7\u4E86\r\u5355\u72EC\u91CD\u4FEE \u7ED9\u6211\u9009 \u8FD9\u5B66\u671F\u7684\u4E00\u95E8\u8BFE\r\u8DDF\u73ED\u91CD\u4FEE \u7ED9\u6211\u9009 \u4E0A\u5B66\u671F\u7684\u6570\u636E\u6316\u6398 "]}},{"poll_type":"group_message","value":{"msg_id":50816,"from_uin":2428190587,"to_uin":1934479515,"msg_id2":318230,"msg_type":43,"reply_ip":176884847,"group_code":1233430645,"send_uin":557002112,"seq":8741,"time":1421218338,"info_seq":28420507,"content":[["font",{"size":10,"color":"000000","style":[0,0,0],"name":"\u5FAE\u8F6F\u96C5\u9ED1"}],"\u5355\u72EC\u91CD\u4FEE\u548C\u8DDF\u73ED\u91CD\u4FEE\u6709\u5565\u533A\u522B",["face",81]," "]}},{"poll_type":"group_message","value":{"msg_id":50815,"from_uin":2428190587,"to_uin":1934479515,"msg_id2":318229,"msg_type":43,"reply_ip":176884847,"group_code":1233430645,"send_uin":2410993702,"seq":8740,"time":1421203853,"info_seq":28420507,"content":[["font",{"size":12,"color":"000000","style":[0,0,0],"name":"\u4EFF\u5B8B"}],"\u4EAE\u7237\uFF0C\u4F60\u53D1\u4E00\u4E0B\u4F60\u4E4B\u524D\u5B9E\u4E60\u7684\u516C\u53F8\u540D\u79F0 "]}},{"poll_type":"group_message","value":{"msg_id":50831,"from_uin":2428190587,"to_uin":1934479515,"msg_id2":318228,"msg_type":43,"reply_ip":176884847,"group_code":1233430645,"send_uin":557002112,"seq":8736,"time":1420369235,"info_seq":28420507,"content":[["font",{"size":10,"color":"000000","style":[0,0,0],"name":"\u5FAE\u8F6F\u96C5\u9ED1"}],"https://github.com/ondrek/bebusy.js/ "]}},{"poll_type":"group_message","value":{"msg_id":50830,"from_uin":2428190587,"to_uin":1934479515,"msg_id2":318227,"msg_type":43,"reply_ip":176884847,"group_code":1233430645,"send_uin":557002112,"seq":8735,"time":1420356708,"info_seq":28420507,"content":[["font",{"size":10,"color":"000000","style":[0,0,0],"name":"\u5FAE\u8F6F\u96C5\u9ED1"}],"http://fritx.github.io/blog/?projects \u50CF\u8FD9\u4E9B\u4E00\u6837 "]}},{"poll_type":"group_message","value":{"msg_id":50813,"from_uin":2428190587,"to_uin":1934479515,"msg_id2":318226,"msg_type":43,"reply_ip":176884847,"group_code":1233430645,"send_uin":290022606,"seq":8738,"time":1420370110,"info_seq":28420507,"content":[["font",{"size":10,"color":"000000","style":[0,0,0],"name":"\u5FAE\u8F6F\u96C5\u9ED1"}],"TMD\u6233\u4E2D\u7B11\u70B9,,,\u7B11\u55B7 "]}},{"poll_type":"group_message","value":{"msg_id":50828,"from_uin":2428190587,"to_uin":1934479515,"msg_id2":318225,"msg_type":43,"reply_ip":176884847,"group_code":1233430645,"send_uin":557002112,"seq":8733,"time":1420356671,"info_seq":28420507,"content":[["font",{"size":10,"color":"000000","style":[0,0,0],"name":"\u5FAE\u8F6F\u96C5\u9ED1"}],"\u5065\u54E5\u8FD8\u6709 yjjapp\u7684ppt\u4E4B\u7C7B\u7684\u5417\uFF1F "]}},{"poll_type":"group_message","value":{"msg_id":50827,"from_uin":2428190587,"to_uin":1934479515,"msg_id2":318224,"msg_type":43,"reply_ip":176884847,"group_code":1233430645,"send_uin":557002112,"seq":8732,"time":1420356663,"info_seq":28420507,"content":[["font",{"size":10,"color":"000000","style":[0,0,0],"name":"\u5FAE\u8F6F\u96C5\u9ED1"}],"\u8BA2\u5355\u8C8C\u4F3C\u662Fok\u7684\u00B7 \u5065\u54E5\u8FD8\u6709 "]}},{"poll_type":"group_message","value":{"msg_id":50820,"from_uin":2428190587,"to_uin":1934479515,"msg_id2":318223,"msg_type":43,"reply_ip":176884847,"group_code":1233430645,"send_uin":2410993702,"seq":8745,"time":1421228509,"info_seq":28420507,"content":[["font",{"size":12,"color":"000000","style":[0,0,0],"name":"\u4EFF\u5B8B"}],"\u4F60\u6570\u636E\u6316\u6398\u7684\u4E0D\u662F\u9009\u8FC7\u4E86\u5417\uFF1F "]}},{"poll_type":"group_message","value":{"msg_id":50826,"from_uin":2428190587,"to_uin":1934479515,"msg_id2":318222,"msg_type":43,"reply_ip":176884847,"group_code":1233430645,"send_uin":557002112,"seq":8731,"time":1420172095,"info_seq":28420507,"content":[["font",{"size":10,"color":"000000","style":[0,0,0],"name":"\u5FAE\u8F6F\u96C5\u9ED1"}],"\u7B49\u7B49\u56E0\u7D20\u7EFC\u5408 "]}},{"poll_type":"group_message","value":{"msg_id":50819,"from_uin":2428190587,"to_uin":1934479515,"msg_id2":318221,"msg_type":43,"reply_ip":176884847,"group_code":1233430645,"send_uin":4183678643,"seq":8744,"time":1421224871,"info_seq":28420507,"content":[["font",{"size":9,"color":"000000","style":[0,0,0],"name":"Helvetica"}],"\u4F60\u600E\u4E48\u8981\u91CD\u9009\uFF1F "]}},{"poll_type":"group_message","value":{"msg_id":50814,"from_uin":2428190587,"to_uin":1934479515,"msg_id2":318220,"msg_type":43,"reply_ip":176884847,"group_code":1233430645,"send_uin":557002112,"seq":8739,"time":1420372031,"info_seq":28420507,"content":[["font",{"size":10,"color":"000000","style":[0,0,0],"name":"\u5FAE\u8F6F\u96C5\u9ED1"}],["face",13]," "]}},{"poll_type":"group_message","value":{"msg_id":50812,"from_uin":2428190587,"to_uin":1934479515,"msg_id2":318219,"msg_type":43,"reply_ip":176884847,"group_code":1233430645,"send_uin":290022606,"seq":8737,"time":1420370079,"info_seq":28420507,"content":[["font",{"size":10,"color":"000000","style":[0,0,0],"name":"\u5FAE\u8F6F\u96C5\u9ED1"}],["cface",{"name":"{5AF10E4A-CBE2-3F71-BB4C-FF3E9B1A63EA}.jpg","file_id":2869450607,"key":"                ","server":"119.147.32.166:80"}]," "]}}]}

{"retcode":102,"errmsg":""}

{"retcode":0,"result":[{"poll_type":"group_web_message","value":{"msg_id":46067,"from_uin":205852690,"to_uin":1934479515,"msg_id2":546114,"msg_type":45,"reply_ip":182424360,"group_code":1083506774,"group_type":1,"ver":1,"send_uin":3011598414,"xml":"\u003c?xml version=\"1.0\" encoding=\"utf-8\"?\u003e\u003cd\u003e\u003cn t=\"h\" u=\"364028813\" i=\"103\" s=\"qun.qq.com/god/images/share-s.gif\" c=\"75797A\"/\u003e\u003cn t=\"t\" s=\"\u5171\u4EAB\u6587\u4EF6\"/\u003e\u003cn t=\"b\"/\u003e\u003cn t=\"t\" l=\"share\" s=\"1\"/\u003e\u003cn t=\"b\"/\u003e\u003cn t=\"t\" s=\"\u4E2A\"/\u003e\u003cn t=\"b\"/\u003e\u003cn t=\"t\" s=\"22:19:32\"/\u003e\u003cn t=\"r\"/\u003e\u003cn t=\"i\" s=\"qun.qq.com/god/images/share-word.gif\"/\u003e\u003cn t=\"b\"/\u003e\u003cn t=\"t\" s=\"\u6BD5\u4E1A\u8BBE\u8BA1\uFF08\u8BBA\u6587\uFF09\u9009\u9898\u7533\u62A5\u8868.doc\"/\u003e\u003cn t=\"b\"/\u003e\u003cn t=\"c\"/\u003e\u003cn t=\"r\"/\u003e\u003cn t=\"t\" l=\"share/download/!102!65e15b82-d3a6-4088-8fbf-b3bf74842374$\u6BD5\u4E1A\u8BBE\u8BA1\uFF08\u8BBA\u6587\uFF09\u9009\u9898\u7533\u62A5\u8868.doc\" s=\"\u7ACB\u5373\u4E0B\u8F7D\"/\u003e\u003cn t=\"s\"/\u003e\u003cn t=\"t\" l=\"share\" s=\"\u67E5\u770B\u5168\u90E8\"/\u003e\u003cn t=\"r\"/\u003e\u003cn t=\"f\" f=\"false\"/\u003e\u003c/d\u003e"}}]}

{ poll_type: 'kick_message',
  msg_id: 40823,
  from_uin: 10000,
  to_uin: 364028813,
  msg_id2: 40824,
  msg_type: 48,
  reply_ip: 0,
  show_reason: 1,
  reason: '您的帐号在另一地点登录，您已被迫下线。如有疑问，请登录 safe.qq.com 了解更多。' }

{"retcode":0,"result":[{"poll_type":"group_web_message","value":{"msg_id":46069,"from_uin":205852690,"to_uin":1934479515,"msg_id2":990579,"msg_type":45,"reply_ip":176496872,"group_code":1083506774,"group_type":1,"ver":1,"send_uin":3011598414,"xml":"\u003c?xml version=\"1.0\" encoding=\"utf-8\"?\u003e\u003cd\u003e\u003cn t=\"h\" u=\"364028813\"/\u003e\u003cn t=\"t\" s=\"\u5171\u4EAB\u6587\u4EF6\"/\u003e\u003cn t=\"b\"/\u003e\u003cn t=\"t\" s=\"\u6BD5\u4E1A\u8BBE\u8BA1\uFF08\u8BBA\u6587\uFF09\u9009\u9898\u7533\u62A5\u8868.doc\"/\u003e\u003c/d\u003e"}},{"poll_type":"group_message","value":{"msg_id":41314,"from_uin":205852690,"to_uin":1934479515,"msg_id2":961001,"msg_type":43,"reply_ip":179405073,"group_code":1083506774,"send_uin":3011598414,"seq":8818,"time":1422195574,"info_seq":28420507,"content":[["font",{"size":9,"color":"000000","style":[0,0,0],"name":"Tahoma"}]," \u0000\n\u0000\u0000\u0000\u0000\u0002\u5B8B\u4F53\r"]}}]}

xml: '<?xml version="1.0" encoding="utf-8"?><d><n t="h" u="931793139" i="103" s="qun.qq.com/god/images/share-s.gif" c="75797A"/><n t="t" s="共享文件"/><n t="b"/><n t="t" l="share" s="1"/><n t="b"/><n t="t" s="个"/><n t="b"/><n t="t" s="23:30:53"/><n t="r"/><n t="i" s="qun.qq.com/god/images/share-pic.gif"/><n t="b"/><n t="t" s="商擎顾问图片.png"/><n t="b"/><n t="c"/><n t="r"/><n t="t" l="share/download/!102!813cfe95-6574-4cba-8e6b-29cf7d7a9f49$商擎顾问图片.png" s="立即下载"/><n t="s"/><n t="t" l="share" s="查看全部"/><n t="r"/><n t="f" f="false"/></d>'

xml: '<?xml version="1.0" encoding="utf-8"?><d><n t="h" u="931793139"/><n t="t" s="共享文件"/><n t="b"/><n t="t" s="商擎顾问图片.png"/></d>' }

```
if (/^(\u0000)+\u0002\u5B8B\u4F53\r$/.test(c[0])) {}
if (/^\u0000.*\u5B8B\u4F53\r?$/.test(c[0])) {}
```

buddies_status_change/ discu_message/
group_message/ group_web_message/ discu_web_message/
message/ file_message/

## change_status

GET http://d.web2.qq.com/channel/change_status2?newstatus=busy&clientid=53999199&psessionid=8368046764001d636f6e6e7365727665725f77656271714031302e3133392e372e313630000003ac000003c4016e04008da3b2156d0000000a403244367261493756316d00000028accb0729165df80b5a07cdbcddb2a9be9702140d8462b43f7d54794e28226968e3ad969de2f7bd19&t=1422293781446

online/ callme/ away/ busy/ silent/ hidden/ offline
