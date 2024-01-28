# HCI on single core devices

## Problem
Single core device implementing both host and controller part, needs to implement HCI communication originally designed for wired connection.
This add a lot of redundancy and inefficiency both in memory usage and performance.

## Draft proposal to replace HCI in single core devices
`err = bt_hci_cmd_send_sync(BT_HCI_OP_LE_READ_PHY, buf, &rsp);`

`err = hci_le_read_phy(cp, &rp);`

`err = bt_hci_cmd_send_sync(BT_HCI_OP_LE_READ_PHY, buf, &rsp);`

1. `bt_hci_cmd_create` // allocate buffer and check success
2. add space for parameters via ``net_buf_add_mem`` // if any
3. fill parameters // if any
4. `bt_hci_cmd_send_sync` returning error and possible reply // question: when out params are present, is it possible to ignore them passing rsp=NULL ? Is it a useful use case ?

How variable length params are treated ? E.g. `bt_hci_cp_host_num_completed_packets`, are always last param with zero size array `[0]` ?
```
int hci_read_local_version_information(cp, rp)
{
  buf = bt_hci_cmd_create();
  // copy param from cp to buf
  bt_fill_cmd_params(buf, cp);
  err = bt_hci_cmd_send_sync(BT_HCI_OP_LE_READ_PHY, buf, &rsp);
  bt_fill_rsp_params(buf, rp);
  return status;

}
```