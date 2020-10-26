
===== frame回避 =====

<html>
<a href="javascript:(function(){var%20url='http://www.g-language.org/cube/cube.js';if(!url.match(/¥?/))url+='?t='+(new%20Date()).getTime();var%20d=document;if(top.frames[0]){ d = top.frames[1].document};var%20e=d.createElement('script');e.charset='UTF-8';e.src=url;d.getElementsByTagName('head')[0].appendChild(e);})();">frame回避用（メニューバー左側前提）</a>
</html>