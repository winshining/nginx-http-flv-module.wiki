# Table of Contents
* [HTTP Live FLV](#http-live-flv)
    * [flv_live](#flv_live)
    * [chunked](#chunked)
* GOP Cache
    * gop_cache
* Pure Audio Threshold
    * pure_audio_threshold
* Virtual Host
    * server_name
* Reverse Proxy
    * proxy_pass
    * upstream
## HTTP Live FLV
#### flv_live

Syntax: `flv_live on|off`  
Context: `location`  
Enable playing live flv stream in this location.

    location /live {
        flv_live on;
    }

#### chunked

Syntax: `chunked on|off`  
Context: `location`  
Add 'Transfer-Encoding: chunked' HTTP header when sending response to the player and enable chunked transmission.
