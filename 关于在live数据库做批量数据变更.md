
# 关于在live数据库做批量数据变更 #
  周末晚上，李某人问我一个update sql里的复杂where条件，一问原来想在线上数据库做批量数量变更，希望通过一个
  update修改目标数据。作为一个有经验的家伙，我心想这不靠谱。
  
  在线上，一条update批量改数据至少有以下两个问题
  1. 修改的数据是不确定的，因为应用没有停，表里的数据随时在变，如果改错了想回滚将非常困难；
  2. 可能会锁表，或者大范围锁数据，导致线上服务异常；
  
靠谱的方法需要有以下步骤

# 推荐步骤 #

## 查出目标数据 ##
找出目标数据，至少包含目标记录的id和期望修改的目标列，定位数据的条件应该且只应该出现在这一步，

        select a.id, xxx, yyy,...
        from a, b
        where [complex condition]
        
该步中的查询条件决定了目标数据范围，通常得到一个文本文件。例如

        mysql -u u_name_xx -h db_machine_xxx.com -P3306 -pxxxxQlvrR db_name --default-character-set=utf8 --batch -e "select a.id, a.xxx, a.yyy from a, b where [condition];" > /tmp/target_data.csv
        
        或者
        
        psql -h pg_db_machine.xxx.com -U xxx db_name -c "copy (
        select a.id, a.xxx
        from a, b
        where [condition]
        ) to stdout " > target_data.csv
        
这一步的查询sql应该保存，因为后续的验证会用到。

## 生成update脚本，必要的话回滚脚本 ##

简单情况一行shell即可，如下

    cat target_data.csv |awk -F'\t' '{print "update schema.[table_name] set xxx = '\''"[new_value]"'\'' where id = '\''"$1"'\'' ;" }' > update.sql
    
复杂情况可能得写个脚本生成sql文件，例如

    cat target_data.csv | python you_script.py update > update.sql
    cat target_data.csv | python you_script.py rollback > rollback.sql    
    
update.sql 是将要执行的变更，rollback.sql 是可能需要执行的回滚。如果你比较有信心也可以先忽略回滚脚本，
target_data.csv文件保留了目标数据的原始值，有必要时再生成回滚脚本也可以。

## 执行变更 ##

简单，将update.sql交给数据库客户端程序执行即可，例如

cat update.sql | mysql -u u_name_xx -h db_machine_xxx.com -P3306 -pxxxxQlvrR db_name > update_result.log

比较不推荐从交互式程序里使用source命令，比如

    mysql>source update.sql
    
因为它木有办法随时停止。
如果愿意的话你可以让变更在后台运行，然后实时检查进度

    ctrl + z
    tailf update_result.log
    
一般来说如果生成的update每次更新一条记录，默认情况一条update对应一个事务，不会有什么问题。

## 验证 ##

首先就是检查上边的update.sql是不是全都正确执行了，比如
    wc -l target_data.csv
    cat update_result.log | grep ''1 rows affected" | wc -l

然后呢，还可以使用第1步的sql。

一般来说上边4步是非常有必要的。如果你在一个大公司，有完善的流程和制度，批量变更线上数据会通过工单系统，这样所有的变更会有审核和记录。

至于开头说的case，靠谱女开发李某还是用一条update搞定了这个变更，她说我会在beta库仔细检查的。
祝你好运喽，娟娟！



