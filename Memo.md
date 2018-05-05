QLISTには先頭の要素とそれ以外の要素で別々の構造体がある

QLIST_HEADは、(name,type)を受け取って
struct name{
  struct type *lh_first;
}

QLIST_ENTRYは、(type)を受け取って
struct {
  struct type *le_next;
  struct type **le_prev;
}を指す

だから、QLIST_INSERT_HEAD(head,elm,field)は、とりあえずリストヘッドに要素を追加すると思えばいい。

struct QemuOpt {
    char *name;
    char *str;

    const QemuOptDesc *desc;
    union {
        bool boolean;
        uint64_t uint;
    } value;

    QemuOpts     *opts;
    QTAILQ_ENTRY(QemuOpt) next;
};

struct QemuOpts {
    char *id;
    QemuOptsList *list;
    Location loc;
    QTAILQ_HEAD(QemuOptHead, QemuOpt) head;
    QTAILQ_ENTRY(QemuOpts) next;
};
