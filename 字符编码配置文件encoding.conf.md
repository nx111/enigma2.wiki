enimga2的字符编码配置文件为 encoding.conf，其每行的基本格式如下两种：
  1.第一种针对的转发器或频道： 
       <tsid>	<onid>	<encoding>
   其中tsid和onid支持十进制或十六进制数，encoding为ISO8859-x，ISO6397、GB2312、GB18030、CP936、BIG5、CP950、UTF8、UTF16LE、UTF16BE 等其中一种。
  2.第二种针对国家设置编码： 
       <contry code>	<encoding>
     其中country code为ISO3166-1的三字节国家代码，编码格式同上。
