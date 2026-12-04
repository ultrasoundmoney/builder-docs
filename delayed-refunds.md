# Delayed Refunds RPC

Query refunds that are paid out later in a batch instead of inside the block. The request and response shapes match BuilderNet's `buildernet_getDelayedRefunds` and `buildernet_getDelayedRefundTotalsByRecipient`, so an existing integration only needs the method names changed.

This compatibility applies to BuilderNet's API as it is today. These methods are versioned independently of BuilderNet's, and we do not guarantee that we will follow future changes to BuilderNet's API.

All numbers are hex-encoded. Block ranges are inclusive. Results only cover blocks up to `indexedUpTo`, which trails the chain head by a few minutes so that blocks can settle as canonical. Bundles whose refund came to zero are not listed.

## ultrasound_getDelayedRefunds

```jsonc
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "ultrasound_getDelayedRefunds",
  "params": [
    {
      "recipient": "0xf6337b38141c019cf7cd7a5752cbdf041a270bbb", // (Required)
      "blockRangeFrom": "0x194ca00", // (Optional) defaults to 0
      "blockRangeTo": "0x194cb00",   // (Optional) defaults to no upper bound
      "cursor": "0x…",               // (Optional) nextCursor from the previous page
      "hash": "0x12407a…"            // (Optional) a bundle hash; requires both range bounds
    }
  ]
}
```

### Response

```jsonc
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "refunds": [
      {
        "amount": "0x2260ff929000",
        "blockNumber": "0x194ca7b",
        "hash": "0x12407a759f41d23594b381b03ce81c88025108357f3be552296adc8154d6e090",
        "recipient": "0xf6337b38141c019cf7cd7a5752cbdf041a270bbb",
        "refundTxHash": "0x…",
        "status": "sent"
      }
    ],
    "nextCursor": "0x…",
    "indexedUpTo": "0x194cf04"
  }
}
```

- `hash` is the bundle hash.
- `status` is `pending` until the batch payout that covers the refund is settled on chain. After that it is `sent`, and `refundTxHash` is the payout transaction. Pending refunds have no `refundTxHash`.
- Refunds come in pages of up to 1000, ordered by block number and then by bundle hash.
- `nextCursor` is present while more refunds may follow. That is either because the page is full, or because the requested range reaches past `indexedUpTo`. To get the next page, repeat the request with the same parameters plus `cursor`. When the range reaches past `indexedUpTo`, the next page waits for indexing to catch up.

## ultrasound_getDelayedRefundTotalsByRecipient

Takes the same `recipient`, `blockRangeFrom` and `blockRangeTo` parameters.

```jsonc
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "indexedUpTo": "0x194cf04",
    "pending": "0xb5db3c7bd6c0ce",
    "received": "0x20069f5c3e7ec60"
  }
}
```

`pending` and `received` are sums in wei over the same refunds that `ultrasound_getDelayedRefunds` lists. `received` sums the `sent` ones.
