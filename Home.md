Welcome to the ELK wiki!

키바나 로그는 /var/log에 처음부터 write되지 않는다. <br>

stdout으로 출력되는데 보려면 <br>

journalctl -u kibana.service --since=today > ~/kibana.log <br>


/var/log에 출력하고 싶다면 <br>

sudo cat /etc/kibana/kibana.yml | grep logging.dest <br>
#logging.dest: stdout <br>
logging.dest: /var/log/kibana.log <br>

위와 같이 stdout을 /var/log/kibana.log로 수정하면 된다.





