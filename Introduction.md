* 후진 오류 검출(BEC)인 CRC를 사용하며
* Go-N-Back

# MiniLink Packet Format



| STX | Length | SEQ | MSG ID | Payload | CRC |
| --- | --- | --- | --- | --- | --- |
|  1 byte | 1 byte | 1 byte | 2 byte | MAX 255  | 2 byte |

- STX : MiniLink 임을 나타내는 고정 값 (**0xFA)**
  - MiniLink : 0xFA
  - MAVLink : 0xFE
  - MavLink2 : 0xFD
- Length : 패킷 전체의 길이를 나타냄
- SEQ : 송신한 패킷의 갯수
- 송신 측에서 1씩 증가하고, 0~255까지 반복한다.
- MSG ID : 패킷의 종류
- Payload : MSG 값
- CRC : 값에 오류가 있었음을 확인

```c
uint8_t magic;              ///< protocol magic marker
uint8_t len;                ///< Length of payload
uint8_t incompat_flags;     ///< flags that must be understood
uint8_t compat_flags;       ///< flags that can be ignored if not understood
uint8_t seq;                ///< Sequence of packet
uint8_t sysid;              ///< ID of message sender system/aircraft
uint8_t compid;             ///< ID of the message sender component
uint8_t msgid 0:7;          ///< first 8 bits of the ID of the message
uint8_t msgid 8:15;         ///< middle 8 bits of the ID of the message
uint8_t msgid 16:23;        ///< last 8 bits of the ID of the message
uint8_t payload[max 255];   ///< A maximum of 255 payload bytes
uint16_t checksum;          ///< CRC-16/MCRF4XX
```