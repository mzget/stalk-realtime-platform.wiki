## WebRTC signaling call diagram.

![signaling call diagram](https://github.com/mzget/stalk-realtime-platform/wiki/assets/WebRTCSignalingCallDiagram.jpg)

## STALK-VOIP Architecture.

![STALK-VOIP Architecture.](https://github.com/mzget/stalk-ionic-sample/wiki/STALK_VOIP_APPLICATION_ARCHITECTURE.png)

### WebRTCService.

For handle "VOIP" feature. We need **WebRTCService** class for manage background job, voip events etc.  

The **WebRTCService** class need to implemented "**IRTCListener**" interface that provide by **ServerEventListener** to force you handle some abstraction method like this
    
    {
        onVideoCall(dataEvent);
        onVoiceCall(dataEvent);
        onHangupCall(dataEvent);
        onTheLineIsBusy(dataEvent);
    }

- **onVideoCall** listener called when someone incoming video-call to you.
- **onVoiceCall** listener called when someone incoming voice-call to you.
- **onHangupCall** listener called when your contact is hangup call.
- **onTheLineIsBusy** listener called when target contact you calling is not available. 

### WebRTCClient.

The most of native "WebRTC" core API that you need to handle them all. To manage peer-connection established, media streaming configuration and data channels. 
**WebRTCClient** that created for this job. 

- Connecting to signaling server, And Manage [PeerConnection established via signaling server](https://github.com/mzget/stalk-ionic-sample/wiki/PeerConnection-established.)
- Setup local media steam.
- Manage remote stream.
- Send and received IceConnectionState, SignalingState, onIceCandidate, onCreateSessionDescription.

### ServerAPIProvider.

**ServerAPIProvider** provide some function for VOIP service.

    public void videoCallRequest(String contactId, String myRtcId, final SimpleListener<JSONObject> callback) 
    public void voiceCallRequest(String contactId, String myRtcId, final SimpleListener<JSONObject> callback)
    public void hangupCall(String myId, String contactId)
    public void theLineIsBusy(String contactId) 
    
Call **videoCallRequest** or **voiceCallRequest** when you need to call to other contact.

   `contactId : string` is a userId of target contact.

   `myRtcId : string` is a your callId it provide from signalling server.

   `callback : function` is a function that call when server response. 
   When fail to call it will response "HTTPcode == 500" with reason. We need to cancel call.  
   
Call **hangupCall** when you need to canceledCall for some scenario. Like
- User press back button.
- User press endCall button.
- User press noAnswerCall button. 

Call **theLineIsBusy** when **WebRTCService.onVideoCall, onVoiceCall** is comming you need to handle call status like lineIsBusy or lineIsIdle status.



     
