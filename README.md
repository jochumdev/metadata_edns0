# metadata_edns0

# Name 
  
Plugin *metadata_edns0* is used for decoding EDNS0 related information from the DNS query and publish it as metadata.


# Description

~~~
metadata_edns0 {
      client_id 0xffed address
      group_id 0xffee hex 16 0 16
      <label> <id> <encoded-format> <params of format ...>
}
~~~

The plugin currently supports the `hex`, `bytes`, and `address` format.
So far, only 'hex' format is supported with params <length> <start> <end>.

The `address` format also decodes the [EDNS0 Client Subnet](https://datatracker.ietf.org/doc/html/rfc7871) option
(`*dns.EDNS0_SUBNET`, option code `0x8`) in addition to generic `EDNS0_LOCAL` options, returning the client address
as a string, e.g.:

~~~
metadata_edns0 {
      client_subnet 0x8 address
}
~~~
