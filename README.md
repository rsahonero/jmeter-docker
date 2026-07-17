## visualizar logs de slaves
docker logs jmeter-slave1
docker logs jmeter-slave2

## comando para ejecutar plan de prueba
docker compose exec jmeter-master jmeter -n -t test-plans/plan.jmx -R jmeter-slave1,jmeter-slave2 -Djava.rmi.server.hostname=jmeter-master -l results/resultado.jtl -e -o results/report-html