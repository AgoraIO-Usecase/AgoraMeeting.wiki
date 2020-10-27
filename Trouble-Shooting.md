> *其他语言版本：[简体中文](https://github.com/AgoraIO-Usecase/AgoraMeeting/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)*

## Security

1. In this sample project, we use [Basic HTTP Authentication](https://docs.agora.io/en/faq/restful_authentication), which will generate the `Authorization` parameter. If you need a more secure way, you can use [Token Authentication](https://docs.agora.io/en/Real-time-Messaging/rtm_get_event?platform=All%20Platforms#a-nametokenauthatoken-authentication) and pass in a `uid` to dynamically generate a token. For more information about how to generate an RTM Token, see [Token Security](https://docs.agora.io/en/Real-time-Messaging/rtm_token?platform=All%20Platforms).
2. If you are worried about the security of the whiteboard sdkToken, you can deploy your own Token generation service.
You should store the `sdkToken` on your server, and see the following documents to deploy a service for generating the token of a whiteboard room. 

**References**

- JS: [Room Authentication](https://developer-en.netless.link/docs/javascript/quick-start/js-token/)
- Android: [Create Room](https://developer-en.netless.link/docs/android/quick-start/android-create-room/)
- iOS：[Create Room](https://developer-en.netless.link/docs/ios/quick-start/ios-create-room/)

**Example**

Request
GET {{tokenServiceUrl}}?channelName={channelName}

| Request parameter          | Type   | Description   |
| :------------ | :----- | :----- |
| `channelName` | String | The channel name |

Response
```
Content-Type: application/json;charset=UTF-8
{
    "msg": "Success",
    "code": 0,
    "data": {

        "boardId": "",
        "boardToken": ""

    }
}
```

## Web

### 1. Use other tools than npm
If you do not use yarn or cnpm to install, remove `node_modules`, `yarn.lock`, `package-lock.json`. 