ORC(Optical Character Recognition,光学字符识别)即通过扫描等光学输入方式将各种票据、报刊、书籍、文稿及其它印刷品的文字转化为图像信息，再利用文字识别技术将图像信息转化为可以使用的计算机输入技术，可应用于银行票据、大量文字资料、档案卷宗、文案的录入和处理领域。

1. centos7安装tesseract

   yum-config-manager --add-repo https://download.opensuse.org/repositories/home:/Alexander_Pozdnyakov/ScientificLinux_7/
   yum update
   yum install tesseract 
   yum install tesseract-langpack-deu

2. 运行tesseract
   tesseract 1.png text

3. cat text.txt可查看该图片对应的文字