Welcome to the ansible-usage wiki!

lineinfile 

ansible -m linefile -a 'regexp=compression state=absent path=/opt/kyuubi/kyuubi/conf/kyuubi-defaults.conf' kyuubi-eda -o

ansible -m replace -a 'regexp=spark.sql.adaptive.advisoryPartitionSizeInBytes=256M replace=spark.sql.adaptive.advisoryPartitionSizeInBytes=410M path=/opt/kyuubi/kyuubi/conf/kyuubi-defaults.conf' kyuubi-eda -o

