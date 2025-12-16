--- 
sidebar_position: 2
---

# Chapter 2: Communication in ROS 2

In the previous chapter, we introduced the core concepts of ROS 2. Now, let's dive deeper into how nodes communicate with each other. This chapter will cover the practical aspects of ROS 2 communication, including the node lifecycle, the publisher-subscriber model, and the request-response model.

## ROS 2 Node Lifecycle

In ROS 2, nodes have a lifecycle that is managed by a lifecycle manager. This allows for more controlled startup and shutdown of nodes, which is especially important in complex robotic systems. The lifecycle states are:

- **Unconfigured**: The initial state of a node.
- **Inactive**: The node is configured but not active. It is not processing data.
- **Active**: The node is active and processing data.
- **Finalized**: The final state of a node before it is destroyed.

## Publisher–Subscriber Model using Topics

The publisher-subscriber model is the most common communication pattern in ROS 2. It is used for asynchronous, one-to-many communication. A node can publish messages to a topic, and any number of other nodes can subscribe to that topic to receive the messages.

### Python Example (rclpy)

Here is a simple example of a publisher and subscriber in Python using `rclpy`:

**Publisher:**
```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class MyPublisher(Node):
    def __init__(self):
        super().__init__('my_publisher')
        self.publisher_ = self.create_publisher(String, 'my_topic', 10)
        self.timer = self.create_timer(0.5, self.timer_callback)
        self.i = 0

    def timer_callback(self):
        msg = String()
        msg.data = f'Hello World: {self.i}'
        self.publisher_.publish(msg)
        self.get_logger().info(f'Publishing: "{msg.data}" ')
        self.i += 1

def main(args=None):
    rclpy.init(args=args)
    my_publisher = MyPublisher()
    rclpy.spin(my_publisher)
    my_publisher.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

**Subscriber:**
```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class MySubscriber(Node):
    def __init__(self):
        super().__init__('my_subscriber')
        self.subscription = self.create_subscription(
            String,
            'my_topic',
            self.listener_callback,
            10)
        self.subscription  # prevent unused variable warning

    def listener_callback(self, msg):
        self.get_logger().info(f'I heard: "{msg.data}"')

def main(args=None):
    rclpy.init(args=args)
    my_subscriber = MySubscriber()
    rclpy.spin(my_subscriber)
    my_subscriber.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

## Request–Response Model using Services

The request-response model is used for synchronous, one-to-one communication. A node can offer a service, and another node can call that service to get a response.

### Python Example (rclpy)

Here is a simple example of a service and client in Python using `rclpy`:

**Service:**
```python
from example_interfaces.srv import AddTwoInts
import rclpy
from rclpy.node import Node

class MyService(Node):
    def __init__(self):
        super().__init__('my_service')
        self.srv = self.create_service(AddTwoInts, 'add_two_ints', self.add_two_ints_callback)

    def add_two_ints_callback(self, request, response):
        response.sum = request.a + request.b
        self.get_logger().info(f'Incoming request\na: {request.a} b: {request.b}')
        return response

def main(args=None):
    rclpy.init(args=args)
    my_service = MyService()
    rclpy.spin(my_service)
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

**Client:**
```python
import sys
from example_interfaces.srv import AddTwoInts
import rclpy
from rclpy.node import Node

class MyClient(Node):
    def __init__(self):
        super().__init__('my_client')
        self.cli = self.create_client(AddTwoInts, 'add_two_ints')
        while not self.cli.wait_for_service(timeout_sec=1.0):
            self.get_logger().info('service not available, waiting again...')
        self.req = AddTwoInts.Request()

    def send_request(self):
        self.req.a = int(sys.argv[1])
        self.req.b = int(sys.argv[2])
        self.future = self.cli.call_async(self.req)

def main(args=None):
    rclpy.init(args=args)
    my_client = MyClient()
    my_client.send_request()

    while rclpy.ok():
        rclpy.spin_once(my_client)
        if my_client.future.done():
            try:
                response = my_client.future.result()
            except Exception as e:
                my_client.get_logger().info(f'Service call failed {e}')
            else:
                my_client.get_logger().info(
                    f'Result of add_two_ints: for {my_client.req.a} + {my_client.req.b} = {response.sum}')
            break

    my_client.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

## Real-time Considerations for Humanoid Robots

For humanoid robots, real-time performance is critical. ROS 2 is designed to be real-time capable, but it requires a real-time operating system (RTOS) and careful tuning of the DDS (Data Distribution Service) middleware. This book will not go into the details of real-time tuning, but it is an important consideration for real-world robotic systems.
