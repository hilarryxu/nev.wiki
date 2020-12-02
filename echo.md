最终实现一个简单的 echo 服务示例代码如下：

```c++
#include "nev/sockets_ops.h"
#include "nev/ip_endpoint.h"
#include "nev/event_loop.h"
#include "nev/tcp_server.h"

using namespace nev;

void OnConnection(const TcpConnectionPtr& conn) {
  if (conn->connected()) {
    conn->setTcpNoDelay(true);
  }
}

void OnMessage(const TcpConnectionPtr& conn, Buffer* buf, base::TimeTicks) {
  conn->send(buf);
}

int main(int argc, char* argv[]) {
  if (argc < 1) {
    fprintf(stderr, "Usage: server <port>\n");
    return -1;
  } else {
    sockets::EnsureSocketInit();

    uint16_t port = static_cast<uint16_t>(atoi(argv[1]));
    IPEndPoint listen_addr(IPAddress::IPv4Localhost(), port);

    EventLoop loop;

    TcpServer server(&loop, listen_addr, "echo");
    server.setConnectionCallback(OnConnection);
    server.setMessageCallback(OnMessage);
    server.start();

    loop.loop();

    return 0;
  }
}
```