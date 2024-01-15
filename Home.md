### 정적인 html 파일 응답

1. client로부터 요청이 들어오면 RequestHandler 객체로 요청이 전달된다.
```
 while ((connection = listenSocket.accept()) != null) {
       Thread thread = new Thread(new RequestHandler(connection));
       thread.start();
}
```
2. InputStream을 bufferedReader를 사용하여 읽어낸다.
3. 읽어낸 정보를 토대로 RequestDto를 활용하여 필요한 정보를 수집한다.
> BufferedReader
```
private void getRequest(InputStream inputStream) throws IOException {
        InputStreamReader inputStreamReader = new InputStreamReader(inputStream);
        BufferedReader bufferedReader = new BufferedReader(inputStreamReader);

        //읽어온 값을 req에 추가하기
        String[] line = bufferedReader.readLine().split(" ");
        req.setMethod(line[0]);
        req.setUrl(line[1]);
    }
```
>ReqeustDto
```
public class RequestDto {
    private String method;
    private String url;
}
```
4. url에 포함된 파일의 이름과 확장자를 활용하여 contentType과 파일의 부모 디렉터리를 지정하고 response 한다.
> setUrl
```
public void setUrl(String string){
        String[] request = string.split("\\?");
        String url = request[0];
        this.url = url;
        this.setType();
        if(request.length>1) {
            String[] params = request[1].split("\\&");

            for (String param : params) {
                String[] data = param.split("\\=");
                this.requestParam.put(data[0], data[1]);
            }
        }
    }
```
> setType
```
private void setType(){
        String fileName = this.url;
        String fileExtension;
        int dotIndex = fileName.lastIndexOf(".");
        if (dotIndex != -1 && dotIndex < fileName.length() - 1) {
            this.type = fileName.substring(dotIndex + 1);
        } else {
            this.type =  ""; // 확장자가 없을 경우 빈 문자열 반환
        }
    }
```


