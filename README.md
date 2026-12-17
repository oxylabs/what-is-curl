# What is cURL and What Does It Mean

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=what-is-curl&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=what-is-curl&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=what-is-curl&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=what-is-curl&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

[<img src="https://img.shields.io/static/v1?label=&message=curl&color=brightgreen" />](https://github.com/topics/curl)

- [What is cURL?](#what-is-curl)

- [Sending requests](#sending-requests)
- [Following redirects](#following-redirects)
- [Connecting through a proxy](#connecting-through-a-proxy)

- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

cURL (client URL) is an open-source command line tool, and a cross-platform library (`libcurl`) used to transfer data between servers, distributed to nearly all new operating systems. cURL programming is used almost everywhere where sending or receiving data through internet protocols is required.

This article gives you an overview of cURL.

For a detailed explanation, see our [blog post](https://oxylabs.io/blog/what-is-curl?utm_source=github&utm_medium=referral&utm_content=what-is-curl&groupid=877). 

## What is cURL?

cURL is a command-line tool for transferring data over a URL, and `libcurl` is the library underneath it. It speaks HTTP and HTTPS along with FTP, SFTP, SMTP, IMAP and a long list of others, and it ships with practically every operating system, which is why so much documentation shows a `curl` command first.

For web work it is the fastest way to ask a precise question: send one request, set exactly the headers you want, follow redirects or refuse to, and see the raw response. Browsers let you copy any request as a cURL command, so reproducing what a page did is a paste away.

This guide covers sending GET and POST requests, posting JSON, following redirects, and routing requests through a proxy with authentication — the parts you need before using cURL against real targets.

## Sending requests

To use curl, write curl followed by the URL. This sends a GET request.

```shell
curl https://httpbin.org/get 
```

 To send a POST request to a URL, the `-d` (or `–data`) flag is used:

```shell
curl -d "name=something&value=somethingelse" https://jsonplaceholder.typicode.com/posts/
```

Sending such a request should return:

```json
{
  "name": "something",
  "value": "somethingelse",
  "id": 101
}
```

We can also send POST requests in JSON form by adding the header `Content-Type: application/json`:

```shell
curl -H "Content-Type: application/json" --data "{\"data\":\"some data\"}"  https://jsonplaceholder.typicode.com/posts/
```

## Following redirects

Add `-L` to follow redirects:

```shell
curl -L https://google.com
```

## Connecting through a proxy

cURL can be used to connect to any destination through a proxy:

```shell
curl --proxy proxyaddress:port https://jsonplaceholder.typicode.com/
```

Credential details can be sent through the `-U` flag.

```shell
curl --proxy proxy:port -U "username:password" https://jsonplaceholder.typicode.com/
```

Some websites will require authentication by themselves before they accept any connection request. A similar flag `-u` is used for server authentication: 

```shell
curl -u username:password https://jsonplaceholder.typicode.com/
```

If you wish to learn more about cURL, see our [blog post](https://oxylabs.io/blog/what-is-curl?utm_source=github&utm_medium=referral&utm_content=what-is-curl&groupid=877).

## Practical use cases

| Use case | The command that does it |
| --- | --- |
| Sending a GET request | `curl https://httpbin.org/get` |
| Posting form data | `curl -d "name=something&value=somethingelse" <url>` |
| Posting JSON | `curl -H "Content-Type: application/json" --data '{"data":"some data"}' <url>` |
| Following redirects | `curl -L https://google.com` |
| Using a proxy | `curl --proxy proxyaddress:port <url>` |
| Authenticating to a proxy or site | `-U "username:password"` for the proxy, `-u` for the site |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=what-is-curl&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### What does cURL stand for?

Client URL. The command-line tool is `curl`; the library other programs build on is `libcurl`.

### What is the difference between `-u` and `-U`?

`-u` authenticates against the target server, `-U` against the proxy. Mixing them up is a common cause of a 407 response that looks like a site rejecting you.

### Why does my request return nothing when the browser shows a page?

cURL returns exactly what the server sent. Anything the browser built afterwards with JavaScript is not in that response — render the page instead, or let [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=what-is-curl&groupid=877) return the finished HTML.

### How do I see the headers cURL sent and received?

Add `-v` for the full exchange, `-I` for response headers alone, or `-i` to print headers and body together. [http-headers-with-curl](https://github.com/oxylabs/http-headers-with-curl) covers the header flags in detail.

### Does cURL work with SOCKS5 proxies?

Yes — use `-x socks5h://host:port` with `-U "customer-USERNAME:PASSWORD"`. The `socks5h` form lets the proxy resolve the hostname, which is what you normally want.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=what-is-curl&groupid=877) — managed fetching, rendering and parsing, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=what-is-curl&groupid=877)
- [What is cURL](https://oxylabs.io/blog/what-is-curl?utm_source=github&utm_medium=referral&utm_content=what-is-curl&groupid=877) — the full write-up
- [cURL with proxy](https://oxylabs.io/blog/curl-with-proxy?utm_source=github&utm_medium=referral&utm_content=what-is-curl&groupid=877) — proxy flags and authentication in depth
- [http-headers-with-curl](https://github.com/oxylabs/http-headers-with-curl) — sending and reading headers
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=what-is-curl&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=what-is-curl&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
