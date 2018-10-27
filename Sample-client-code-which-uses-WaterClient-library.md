Sample code using WaterClient

```cpp
#include <waterClient.h>

#define SLAVE_ID 101
#define CONNECT_TIMEOUT_SEC 5
#define PIN_CONNECTED_TO_BOTH_DE_AND_RE 3

using namespace water;

WaterClient* waterClient;

void setup()
{
        waterClient = new WaterClient(
           PIN_CONNECTED_TO_BOTH_DE_AND_RE, &Serial1, SLAVE_ID, CONNECT_TIMEOUT_SEC);

        LOG("mirek started");
}

void sleepWithProcess()
{
        uint32_t n = 1000;
        while (n--) waterClient->keepCommunicationAlive();
}

void loop()
{
        WaterClient::UserId userId = 174;
        WaterClient::Pin pin = 1234;
        WaterClient::RfidId rfidId = 45678910;

        LOG("mirek: login");

        WaterClient::LoginReply reply1 =
                        waterClient->loginByUser(userId, pin);
        LOG("mirek: reply1 got");
        LOG(static_cast<int>(reply1.status));

        waterClient->logout(5);

        sleepWithProcess();

        WaterClient::LoginReply reply2 =
                        waterClient->loginByRfid(rfidId);

        LOG("mirek: reply2 got, status:");
        LOG(static_cast<int>(reply2.status));

        waterClient->logout(13);

        LOG("mirek: logout");

        sleepWithProcess();

        //delay(10000);
}
```