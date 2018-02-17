<？php
require_once  __DIR__  。 ' /vendor/autoload.php ' ;
$ httpClient  =  new  \ LINE \ LINEBot \ HTTPClient \ CurlHTTPClient（getenv（' 4Xm8tAupwIvxhBK3zUkJW+9AS6BsXcemgqWyTnLu5nttbialaN3Gp1OaoM9pX51zLB+t2bOVGDA9LeeGuN2Vz1vgFJohDUaBEdWJ7EGJQnFNrsASrYNILrXW0YfUlHRztZM71hS0Ta2iKw+2UBBZPgdB04t89/1O/w1cDnyilFU=
 '））;
$ bot  =  new  \ LINE \ LINEBot（$ httpClient、[ ' channelSecret '  =>  getenv（' cfbfb9019c2ac5251227d1d34fde7ad1
 '）]）;
$ signature  =  $ _SERVER [ " HTTP_ " 。 \ LINE \ LINEBot \ Constant \ HTTPHeader :: LINE_SIGNATURE ];
$イベント =  $ボット- > parseEventRequest（のfile_get_contents（' PHP：//入力'）、$署名）。
foreachの（$イベント として $イベント）{
  $ profile  =  $ bot - > getProfile（$イベント- > getUserId（））- > getJSONDecodedBody（）;
  $ displayName  =  $ profile [ ' displayName ' ];
  if（$ event  instanceof  \ LINE \ LINEBot \ Event \ MessageEvent）{
    if（$ event  instanceof  \ LINE \ LINEBot \ Event \ MessageEvent \ TextMessage）{
      もし（$イベント- >のgetText（）===  'こんにちは'）{
        $ bot - > replyMessage（$イベント- > getReplyToken（）、
          （新しい \ LINE \ LINEBot \ MessageBuilder \ MultiMessageBuilder（））
            - >追加（新しい \ LINE \ LINEBot \ MessageBuilder \ StickerMessageBuilder（1、17））
            - >追加（新しい \ LINE \ LINEBot \ MessageBuilder \ TextMessageBuilder（' こんにちは！'。 $ displayName  。 'さん'）））
        ）;
      } else {
        $ bot - > replyMessage（$イベント- > getReplyToken（）、
          （新しい \ LINE \ LINEBot \ MessageBuilder \ MultiMessageBuilder（））
            - >追加（新しい \ LINE \ LINEBot \ MessageBuilder \ TextMessageBuilder（'「こんにちは」と呼びかけて下さいね！'））
            - >追加（新しい \ LINE \ LINEBot \ MessageBuilder \ StickerMessageBuilder（1、4））
        ）;
      }
    }
    続ける ;
  }
}
？>
