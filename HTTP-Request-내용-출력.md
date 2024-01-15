### request의 내용 출력하기
* LoggerFactory를 활용하여 log를 출력한다.
```
private static final Logger logger = LoggerFactory.getLogger(RequestHandler.class);
```
* RequestDto에 저장한 값들을 출력한다.
```
public void requestInfo(){
        logger.debug("method : "+this.method);
        logger.debug("url : "+this.url);
        logger.debug("[ requestParams ]");
        for (Map.Entry<String, String> entry : this.requestParam.entrySet()) {
            String key = entry.getKey();
            String value = entry.getValue();
            System.out.println(key + ":" + value);
        }
    }
```