git clone https://github.com/mozillazg/pinyin-data.git

go run gen_pinyin_dict.go pinyin-data/pinyin.txt ../pinyin_dict.go
