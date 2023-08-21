ansible -m linefile -a 'regexp=compression state=absent path=/opt/kyuubi/kyuubi/conf/kyuubi-defaults.conf' kyuubi-eda -o

ansible -m linefile -a 'line=spark.sql.crossJoin.enabled=false insertafter=EOF state=present path=/opt/kyuubi/kyuubi/conf/kyuubi-defaults.conf' kyuubi-eda -o