安装
pip install pillow，
pip install pytesseract
安装tesseract
https://github.com/UB-Mannheim/tesseract
代码示例：
`import requests`
`from bs4 import BeautifulSoup`
`from PIL import Image`
`import pytesseract`
`import time`
`url='http://kdjw.hnust.cn/kdjw/Logon.do?method=logon'`
`verify_url='http://kdjw.hnust.cn/kdjw/verifycode.servlet'`
`headers={'User-Agent': 'Mozilla/4.0 (compatible; MSIE 7.0; Windows NT 10.0; WOW64; Trident/7.0; .NET4.0C; .NET4.0E; .NET CLR 2.0.50727; .NET CLR 3.0.30729; .NET CLR 3.5.30729; InfoPath.3)'}`
`kdjw_session = requests.Session()`
`requests=kdjw_session.get(url,headers=headers)`
`soup = BeautifulSoup(requests.content,"html.parser")`
`#img = soup.find("img")["src"]`
`#下载验证码到本地`
`verify=kdjw_session.get(verify_url,headers=headers,verify=False)`
`with open('C:/Users/Mr.wei/Desktop/verify/verify.png', 'wb') as f:`
    `f.write(verify.content)`
    `time.sleep(3)`
`im = Image.open('C:/Users/Mr.wei/Desktop/verify/verify.png')`
`#im.show()`
`imgry = im.convert('L')#灰度`
`threshold=140`
`table=[]`
`#0表示黑色,1表示白色`
`for i in range(256):`
    `if i<threshold:`
        `table.append(0)`
    `else:`
        `table.append(1)`
`time.sleep(3)`
`out=imgry.point(table,'1')`
`print(out)`
`out.show()`
`imgry.save("C:/Users/Mr.wei/Desktop/verify/verify1.png")`
`img=Image.open('C:/Users/Mr.wei/Desktop/verify/verify1.png')`
`out_resize = img.resize((233,74))`
`out_resize.save("C:/Users/Mr.wei/Desktop/verify/verify2.png")`
`#out_resize.show()`
`#图片信息`
`info = {`
    `"offsetWidth": 5,   #宽度偏移`
    `"offsetHeight": 5,  #高度偏移`
    `"wordNum": 1,       #字符数量`
    `"wordWidth": 180,    #字符宽度`
    `"wordHeight": 60,   #字符高度`
    `"wordSpace": -12     #字符空隙`
`}`
`im = Image.open("C:/Users/Mr.wei/Desktop/verify/verify2.png")`
`for j in range(info['wordNum']):`
    `beginX = info['offsetWidth'] + (info['wordWidth'] + info['wordSpace']) * j`
    `beginY = info['offsetHeight']`
    `endX = beginX + info['wordWidth']`
    `endY = beginY + info['wordHeight']`
    `box = (beginX, beginY, endX, endY)`
    `im.crop(box).save('C:/Users/Mr.wei/Desktop/verify/verify3.png')`
`time.sleep(3)`
`#对于识别错误的 采用该表进行修正`
`rep={`
    `'￥':'v',  '¥ ':'v', '¥':'v','w':'v','W':'v',  'U':'v','y':'v',`
    `'i':'1','t':'1','j':'1', '4':'1','k':'x',  'e':'c',`
    `'E':'c', 'a':'3', '#':'z',`
    `'M':'n',  'h':'b','6':'b','s':'3',`
    `"'":'','|':'',`
    `'-':'', 'Y':'v','—':'',`
    `'B':'3',  '.':'', '>':'',`
    `'~':'','¢':'c','°':'',`
    `'o':'c','t':'','\ ':'',',':'','"':'','‘':''`
    `};`
`text=pytesseract.image_to_string(Image.open('C:/Users/Mr.wei/Desktop/verify/verify3.png'))`
`#取出字符串内的空格`
`text=''.join(text.split())`
`print(text)`
`for r in rep:`
        `text = text.replace(r,rep[r])`
`verify_value=text.lower()`
`print(verify_value)`
`dlfl = soup.find('input',{'name':'dlfl'})['value']`
`data = {`
    `'dlfl':dlfl,`
    `'USERNAME':'',`
    `'PASSWORD':'',`
    `'RANDOMCODE':verify_value`
`}`
`status=kdjw_session.post(url,data=data,headers=headers)`
`f = kdjw_session.get('http://kdjw.hnust.cn/kdjw/framework/main.jsp',headers=headers)`
`#print(f.content.decode())`



