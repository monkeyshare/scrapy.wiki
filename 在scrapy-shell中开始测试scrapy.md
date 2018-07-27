url='https://www.amazon.com/s/ref=nb_sb_noss_2?url=search-alias%3Daps&field-keywords=mattress+pad&rh=i%3Aaps%2Ck%3Amattress+pad'
headers={'user-agent':'Mozilla/5.0 (Windows NT 10.0; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/68.03440.75 Safari/537.36'}
request=scrapy.Request(url,headers=headers)
fetch(request)
 print(response.xpath('//li[contains(@id,"result_")]/@data-asin').extract_first())

xpath备忘地址:https://www.cnblogs.com/MUMO/p/5732836.html
