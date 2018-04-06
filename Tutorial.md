How to use this module, please refer to [README.md](https://github.com/winshining/nginx-http-flv-module/blob/master/README.md).  

**Note** that if a stream is played base on HTTP, make sure that if the player support **HTTP chunked transmission**. It is certain that the latest versions of VLC, OBS and flv.js support it, while mpv doesn't.  

In case of **players don't understand Transfer-Encoding: chunked HTTP header**, please **DO** set `chunked_transfer_encoding off;` in a location where `flv_live on;` is set, or play will fail.