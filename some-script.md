story| grep xargs | tail -10
LIST="   deleted:    app/design/frontend/TemplateMonster/theme048/web/instar/downloads/outdoor/2905er (1).jpg                                                                                                               
        deleted:    app/design/frontend/TemplateMonster/theme048/web/instar/downloads/outdoor/2905er (2).jpg         
        deleted:    app/design/frontend/TemplateMonster/theme048/web/instar/downloads/outdoor/3011er (1).jpg         
        deleted:    app/design/frontend/TemplateMonster/theme048/web/instar/downloads/outdoor/3011poeer (1).jpg     
        deleted:    app/design/frontend/TemplateMonster/theme048/web/instar/downloads/outdoor/4010er (1).jpg    
        deleted:    app/design/frontend/TemplateMonster/theme048/web/instar/downloads/outdoor/5907er (1).jpg    
        deleted:    app/design/frontend/TemplateMonster/theme048/web/instar/downloads/outdoor/5907perfect-cube-silver (1).jpg
        deleted:    app/design/frontend/TemplateMonster/theme048/web/instar/downloads/outdoor/6001box_black_web (1).jpg
        deleted:    app/design/frontend/TemplateMonster/theme048/web/instar/downloads/outdoor/6014-mit-box-black_1 (1).jpg
        deleted:    app/design/frontend/TemplateMonster/theme048/web/instar/downloads/outdoor/6014-mit-box-white_1 (1).jpg
        deleted:    app/design/frontend/TemplateMonster/theme048/web/instar/downloads/outdoor/7011er (1).jpg        
        deleted:    app/design/frontend/TemplateMonster/theme048/web/instar/downloads/outdoor/8015install (1).png
        deleted:    app/design/frontend/TemplateMonster/theme048/web/instar/downloads/outdoor/8015install (2).png
        deleted:    app/design/frontend/TemplateMonster/theme048/web/instar/downloads/outdoor/8015manual (1).png "
echo "$LIST" | cut -d":" -f2 | xargs -0 git rm
echo "$LIST" | wc -l
while [ $count -le $total ]
do
git rm "`echo $LIST | sed "$count q;d" | cut -d : -f2 | awk '$1=$1'`"; count=$(( count + 1 ))
done
