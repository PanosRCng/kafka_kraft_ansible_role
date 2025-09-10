# ansible role - kafka kraft docker stack (kafka / kafbat-ui)

#### hosts.yml - inventory example
```
---

kafka:
  hosts:
    host1.example:
      controller:
        kafka_node_id: 2
      broker:
        kafka_node_id: 1
        kafka_broker_external_port: 9092
      kafbat_ui: true

```

#### kafka.yml - playbook example
```
---

- name: Deploy kafka kraft

  hosts: kafka

  gather_facts: false

  become: true

  roles:
    - kafka

  vars:

    ansible_user: example_user

    docker_user: example_user

    kafka_docker_stack_directory: "/home/example_user/docker_stacks/kafka_docker_stack"

    kafka_docker_stack_compose_file: "kafka.yml"

    kafka_network_subnet: "172.17.0.0/24"
    kafka_network_gateway: "172.17.0.1"

    kafka_cluster_id: "example_kafka_cluster_id"
    kafka_cluster_name: "example_kafka_cluster_name"

    kafka_controller_port: 9093

    kafka_broker_external_port: 9092

    kafka_jmx_port: 9999
    
    kafbat_ui_port: 8086

```