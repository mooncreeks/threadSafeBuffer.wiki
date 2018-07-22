# Introduction:

An example of thread-safe double-buffering implemented in C++

scenario: a multithreaded business system writes data to memory, while a synchronous thread reads data and synchronizes to redis.

# Dsigning scheme：

**For the business is well suited to the map structure, a two-layer map is adopted.**

`typedef std::map<int,int> EventCountMap;`
`typedef std::map<int,EventCountMap> RuleEventCountMap;`

In order to achieve read/write separation, double buffering, one reading and one writing are adopted.
**Since std::map is not thread safe, it needs to be locked when reading and writing.**

`class BufferProc`
`{`
`public:`
`    BufferProc();`
`    ~BufferProc();`
`    int init();`
`    RuleEventCountMap * get();`
`    int set(int key, int field_key, int field_value);`
`    void clear();`
`private:`
`    MutexLock buffer_map_mutex;`
`    RuleEventCountMap *buffer_map_A_ptr;`
`    RuleEventCountMap *buffer_map_B_ptr;`
`    RuleEventCountMap *buffer_map_producer_ptr;`
`    RuleEventCountMap *buffer_map_consumer_ptr;	`
`};`


init() is used to initialize the double buffer

get() exchange the buffer_map_producer_ptr and buffer_map_consumer_ptr,then return RuleEventCountMap *

set(int key, int field_key, int field_value) is used for producer insert data

celar() is used to clear the buffer.

