ansible -m group -a 'name=test state=present' kyuubi-test

ansible -m user -a 'name=test group=test state=present' kyuubi-test

***

ansible-playbook -i /etc/ansible/hosts create-user.yml

\- hosts: master<br>
\- tasks:<br>
  &emsp;\- name:Create User<br>
      &emsp;&emsp;user:<br>
      &emsp;&emsp;&emsp;name: test1<br> 
      &emsp;&emsp;&emsp;password: "{{ 'password' | password_hash('sha512') }}" <br>
      &emsp;&emsp;&emsp;state: present