chan_dongle is an Asterisk channel driver for Huawei UMTS/3G USB modems (dongles). At this moment, the supported features are:

* Voice calls, dialling by modem name, group, round robin, provider name, [IMEI](http://en.wikipedia.org/wiki/International_Mobile_Equipment_Identity) or [IMSI](http://en.wikipedia.org/wiki/IMSI).
* Call waiting
* Call holding
* Conference (multiparty) call
* Send SMS from [CLI](http://www.voip-info.org/wiki/view/Asterisk+CLI), [asterisk manager](http://www.voip-info.org/wiki/view/Asterisk+manager+API) and dialplan
* Receive SMS (latin charset and multiline included)
* Send [USSD](http://en.wikipedia.org/wiki/Unstructured_Supplementary_Service_Data)
* Receive USSD (latin charset and multiline included)
* Send [DTMF](http://en.wikipedia.org/wiki/Dual-tone_multi-frequency_signaling) (excluding A,B,C,D letters not supported by Huawei)
* Receive DTMF