# 在wiki中导入图片的方法
* **clone wiki**:首先先创建一个repository,然后把这个rep的wiki  clone到本地（git clone https:github.com/suhe1994/Test_addimag.wiki.git  ./Test_addimag）(一般默认存储在/users/hesu/github中)

* **创建图片目录**：在Test-addimag.wiki的同级目录下创建目录./images。

* **在iamges中添加图片**：有cp命令等往./images中添加图片

* **把图片提交到git上**：用如下的命令：
> 1. git add images
> 1. git commit -m "add images file"
> 1. git push

* **在wiki中引用图片**：在用导入图片后地址栏写上**(image/1.jpeg)**