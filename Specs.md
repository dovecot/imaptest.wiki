# Specifications

- [RFC 3501](http://www.ietf.org/rfc/rfc3501.txt): IMAP4rev1

  - [Problems with RFC
    3501](https://imapwiki.org/Specs/Specs/Rfc3501Problems#)

IETF groups:

- [IETF imap charter](http://datatracker.ietf.org/wg/imap/charter/)
  (1993; concluded)

- [IETF imapext
  charter](http://datatracker.ietf.org/wg/imapext/charter/) (2000;
  concluded)

- [IETF LEMONADE
  charter](http://datatracker.ietf.org/wg/lemonade/charter/) (2003;
  concluded)

- [IETF morg charter](http://datatracker.ietf.org/wg/morg/charter/)
  (2009; concluded)

- [IETF imapmove
  charter](http://datatracker.ietf.org/wg/imapmove/charter/) (2012;
  concluded)

- [IETF qresync
  charter](http://datatracker.ietf.org/wg/qresync/charter/) (2013;
  concluded)

- [IETF imapapnd
  charter](http://datatracker.ietf.org/wg/imapapnd/charter/) (2014;
  concluded)

- [IETF extra charter](https://datatracker.ietf.org/wg/extra/about/)
  (2017; active)

IMAP extensions and server support:

|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|
| **RFC** | **Name** | **Capability name** | **[Agorum Core](http://www.agorum.com/homepage/english/product-overview-of-open-source-dms-ecm.html)** | **[Apache James](http://james.apache.org/protocols/imap4.html)** | **[Archive​opteryx](http://archiveopteryx.org)** | **[Axigen](http://www.axigen.com/docs/70/RFCs-Currently-Implemented-by-AXIGEN_191.html)** | **[Citadel](http://www.citadel.org/)** | **[Communigate Pro](http://www.communigate.com/cgatepro/Features.html#IMAP)** | **[Courier](http://www.courier-mta.org/imap/)** | **[Cyrus](https://www.cyrusimap.org)** | **[DBMail](http://www.dbmail.org/)** | **[Dovecot](http://www.dovecot.org/)** | **[GMail](http://www.gmail.com/)** | **[IceWarp](http://www.icewarp.com)** | **[Isode](http://www.isode.com/products/m-box.html)** | **[Kerio Connect](http://www.kerio.com/products/kerio-connect)** | **[MDaemon](http://www.altn.com/)** | **[Microsoft Exchange](https://office.microsoft.com/en-us/)** | **[Oracle](http://www.oracle.com/us/products/applications/communications/unified-communications/messaging-server/overview/index.html)** | **[UW-IMAP](http://www.washington.edu/imap/)** | **[WinGate 7](http://www.wingate.com/)** | **[Zimbra](http://www.zimbra.com/)** |
| 2087 | [IMAP4 QUOTA extension](http://www.ietf.org/rfc/rfc2087.txt) | QUOTA | no | 3.0 | yes | yes | no | yes | yes | yes | yes | v1.0 | yes | yes | yes | yes | yes | no | yes | no | no | yes |
| 2177 | [IMAP4 IDLE command](http://www.ietf.org/rfc/rfc2177.txt) | IDLE <sup>(L)</sup> | yes | yes | yes | yes | no | yes | yes | v2.0 | yes | v1.0 | yes | yes | yes yes | yes | yes | v6.3 | yes | yes | yes |
| 2193 | [IMAP4 Mailbox Referrals](http://www.ietf.org/rfc/rfc2193.txt) | MAILBOX-REFERRALS | no | no | no | no | no | no | no | v2.1 | no | no | no | no | no | no | no | no | no | yes | no | no |
| 2221 | [IMAP4 Login Referrals](http://www.ietf.org/rfc/rfc2221.txt) | LOGIN-REFERRALS | no | no | no | no | no | yes | no | no | no | v1.0 | no | no | no | no | no | no | v7.0 | yes | no | yes |
| 2342 | [IMAP4 Namespace](http://www.ietf.org/rfc/rfc2342.txt) | NAMESPACE <sup>(L)</sup> | yes | yes | yes | yes | yes | yes | yes | v1.6 | yes | v1.0 | yes | yes | yes | yes | yes | yes | yes | yes | no | yes |
| 2971 | [IMAP4 ID extension](http://www.ietf.org/rfc/rfc2971.txt) | ID | no | no | yes | no | yes | yes | no | v1.6 | no | v1.2 | yes | yes | no | yes | no | yes | v7u4 | no | yes | yes |
| 3348 | [IMAP4 Child Mailbox Extension](http://www.ietf.org/rfc/rfc3348.txt) | CHILDREN | yes | yes | yes | yes | no | yes | yes | v2.1 | yes | v1.0 | yes | yes | no | no | no | yes | yes | yes | no | yes |
| 3502 | [IMAP4 MULTIAPPEND Extension](http://www.ietf.org/rfc/rfc3502.txt) | MULTIAPPEND | yes | no | yes | yes | no | yes | no | v2.0 | no | v1.0 | no | no | yes | no | no | no | no | yes | no | yes |
| 3516 | [IMAP4 Binary Content Extension](http://www.ietf.org/rfc/rfc3516.txt) | BINARY <sup>(L)</sup> | no | no | yes | no | no | yes | no | v2.2 | no | v2.2 | no | no | yes | no | yes | no | yes | yes | no | yes |
| 3691 | [IMAP4 UNSELECT command](http://www.ietf.org/rfc/rfc3691.txt) | UNSELECT | yes | yes | yes | no | no | yes | no | v1.6 | yes | v1.0 | yes | yes | yes | yes | yes | yes | v6.3 | yes | yes | yes |
| 4314 | [IMAP4 Access Control List (ACL) Extension](http://www.ietf.org/rfc/rfc4314.txt) | ACL | no | 3.0 | yes | yes | yes | yes | yes | yes | yes | v1.2 | no | v10.0 | yes | yes | yes | no | v7u5 | no | no | yes |
| 4314 | [IMAP4 Access Control List (ACL) Extension](http://www.ietf.org/rfc/rfc4314.txt) | RIGHTS=\* | no | no | no | no | no | no | no | v2.3 | no | v1.2 | no | no | yes | no | no | no | v7u5 | no | no | yes |
| 4315 | [IMAP UIDPLUS extension](http://www.ietf.org/rfc/rfc4315.txt) | UIDPLUS <sup>(L)</sup> | yes | yes | yes | yes | yes | yes | yes | v1.6 | no | v1.1 | yes | yes | yes | yes | yes | yes | yes | yes | yes | yes |
| 4467 | [IMAP - URLAUTH Extension](http://www.ietf.org/rfc/rfc4467.txt) | URLAUTH <sup>(L)</sup> | no | no | yes | no | no | no | no | v2.4 | no | v2.2 | no | no | yes | no | no | no | v7.0 | no | no | no |
| 4469 | [IMAP CATENATE Extension](http://www.ietf.org/rfc/rfc4469.txt) | CATENATE <sup>(L)</sup> | no | no | yes | no | no | no | no | v2.3 | no | v2.2 | no | no | yes | no | no | no | v7.0 | no | no | yes |
| 4731 | [IMAP4 Extension to SEARCH Command for Controlling What Kind of Information Is Returned](http://www.ietf.org/rfc/rfc4731.txt) | ESEARCH <sup>(L)</sup> | no | yes | yes | no | no | yes | no | v2.4 | no | v1.2 | yes | no | yes | no | no | no | v7.0 | yes | yes | yes |
| 4959 | [IMAP Extension for Simple Authentication and Security Layer (SASL) Initial Client Response](http://www.ietf.org/rfc/rfc4959.txt) | SASL-IR <sup>(L)</sup> | no | yes | yes | no | no | yes | no | v2.2 | no | v1.1 | yes | no | yes | no | no | yes | v7.0 | yes | yes | yes |
| 4978 | [The IMAP COMPRESS Extension](http://www.ietf.org/rfc/rfc4978.txt) | COMPRESS=DEFLATE <sup>(L)</sup> | no | no | yes | no | no | no | no | v2.4 | no | v2.0 | yes | no | yes | no | yes | no | no | no | yes | yes |
| 5032 | [WITHIN Search Extension to the IMAP Protocol](http://www.ietf.org/rfc/rfc5032.txt) | WITHIN | yes | yes | yes | no | no | no | no | v2.4 | no | v1.2 | no | no | yes | no | no | no | v7.0 | yes | yes | yes |
| 5161 | [The IMAP ENABLE Extension](http://www.ietf.org/rfc/rfc5161.txt) | ENABLE <sup>(L)</sup> | no | yes | yes | no | no | no | no | yes | no | v1.2 | yes | no | yes | no | no | no | v7.0 | no | yes | yes |
| 5182 | [IMAP Extension for Referencing the Last SEARCH Result](http://www.ietf.org/rfc/rfc5182.txt) | SEARCHRES | no | yes | no | no | no | no | no | v3.8 | no | v1.2 | no | no | yes | no | no | no | v7u2 | no | no | yes |
| 5255 | [IMAP Internationalization](http://www.ietf.org/rfc/rfc5255.txt) | I18NLEVEL=1 <sup>(L)</sup> | no | yes | no | no | no | no | no | no | no | v1.1 | no | no | no | no | no | no | no | yes | no | yes |
| 5255 | [IMAP Internationalization](http://www.ietf.org/rfc/rfc5255.txt) | I18NLEVEL=2 | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no |
| 5255 | [IMAP Internationalization](http://www.ietf.org/rfc/rfc5255.txt) | LANGUAGE | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | yes | no | no | no |
| 5256 | [IMAP SORT and THREAD Extensions](http://www.ietf.org/rfc/rfc5256.txt) | SORT <sup>(L)</sup> | no | no | yes | no | no | no | yes | v2.0 | yes | v1.0 | no | yes | yes | yes | no | no | v6.3 | yes | no | yes |
| 5256 | [IMAP SORT and THREAD Extensions](http://www.ietf.org/rfc/rfc5256.txt) | THREAD=ORDEREDSUBJECT | no | no | no | no | no | no | yes | v2.0 | yes | v2.1.10 | no | yes | yes | no | no | no | v7.0 | yes | no | yes |
| 5256 | [IMAP SORT and THREAD Extensions](http://www.ietf.org/rfc/rfc5256.txt) | THREAD=REFERENCES | no | no | no | no | no | no | yes | v2.0 | no | v1.0 | no | no | yes | no | no | no | v7.0 | yes | no | no |
| 5257 | [IMAP - ANNOTATE Extension](http://www.ietf.org/rfc/rfc5257.txt) | ANNOTATE-EXPERIMENT-1 | no | no | yes | no | no | no | no | v2.5 | no | no | no | no | no | no | no | no | v7.0 | no | no | no |
| 5258 | [IMAP4 - LIST Command Extensions](http://www.ietf.org/rfc/rfc5258.txt) | LIST-EXTENDED | no | no | yes | no | no | no | no | v2.4 | no | v1.1 | no | no | yes | no | no | no | no | no | no | yes |
| 5259 | [IMAP - CONVERT Extension](http://www.ietf.org/rfc/rfc5259.txt) | CONVERT <sup>(L)</sup> | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no |
| 5267 | [Contexts for IMAP4](http://www.ietf.org/rfc/rfc5267.txt) | ESORT <sup>(L)</sup> | no | no | no | no | no | no | no | v3.4 | no | v1.2 | no | no | no | no | no | no | v7.0 | no | no | yes |
| 5267 | [Contexts for IMAP4](http://www.ietf.org/rfc/rfc5267.txt) | CONTEXT=SEARCH <sup>(L)</sup> | no | no | no | no | no | no | no | no | no | v1.2 | no | no | yes | no | no | no | v7.0 | no | no | no |
| 5267 | [Contexts for IMAP4](http://www.ietf.org/rfc/rfc5267.txt) | CONTEXT=SORT <sup>(L)</sup> | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | v7.0 | no | no | no |
| 5464 | [The IMAP METADATA Extension](http://www.ietf.org/rfc/rfc5464.txt) | METADATA | no | 3.0 | no | no | no | no | no | v2.5 | no | v2.2.7 | no | yes | no | no | no | no | v7.0.5 | no | no | no |
| 5465 | [The IMAP NOTIFY Extension](http://www.ietf.org/rfc/rfc5465.txt) | NOTIFY <sup>(L)</sup> | no | no | no | no | no | no | no | v3.10 | no | v2.2 | no | no | no | no | no | no | no | no | no | no |
| 5466 | [IMAP4 Extension for Named Searches (Filters)](http://www.ietf.org/rfc/rfc5466.txt) | FILTERS | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no |
| 5524 | [Extended URLFETCH for Binary and Converted Parts](http://www.ietf.org/rfc/rfc5524.txt) | URLAUTH=BINARY | no | no | no | no | no | no | no | v2.4 | no | v2.2 | no | no | no | no | no | no | no | no | no | no |
| 5530 | [IMAP Response Codes](http://www.ietf.org/rfc/rfc5530.txt) | \- | no | no | yes | no | no | no | no | no | no | v1.2 | FIXME | no | FIXME | no | no | no | v7.0.5 | no | no | no |
| 5550 | [The Internet Email to Support Diverse Service Environments (Lemonade) Profile](http://www.ietf.org/rfc/rfc5550.txt) | URL-PARTIAL <sup>(L)</sup> | no | no | no | no | no | no | no | v3.8 | no | v2.2 | no | no | no | no | no | no | yes | no | no | no |
| 5819 | [IMAP4 Extension for Returning STATUS Information in Extended LIST](http://www.ietf.org/rfc/rfc5819.txt) | LIST-STATUS | no | no | no | no | no | no | no | v2.5 | no | v1.2 | no | no | no | no | no | no | v8.0 | no | no | no |
| 5957 | [Display-Based Address Sorting for the IMAP4 SORT Extension](http://www.ietf.org/rfc/rfc5957.txt) | SORT=DISPLAY | no | no | yes | no | no | no | no | yes | no | v1.2 | no | no | no | no | no | no | v8.0 | no | no | no |
| 6154 | [IMAP LIST Extension for Special-Use Mailboxes](http://www.ietf.org/rfc/rfc6154.txt) | SPECIAL-USE | no | no | no | no | no | no | no | v2.5 | no | v2.1 | no | no | v16.1 | no | no | no | v8.0 | no | no | no |
| 6154 | [IMAP LIST Extension for Special-Use Mailboxes](http://www.ietf.org/rfc/rfc6154.txt) | CREATE-SPECIAL-USE | no | no | no | no | no | no | no | v2.5 | no | no | partial | v10.0? | no | no | no | no | v8.0 | no | no | no |
| 6203 | [IMAP4 Extension for Fuzzy Search](http://www.ietf.org/rfc/rfc6203.txt) | SEARCH=FUZZY | no | no | no | no | no | no | no | v3.0 | no | v2.1 | no | no | no | no | no | no | no | no | no | no |
| 6785 | [Support for Internet Message Access Protocol (IMAP) Events in Sieve](http://www.ietf.org/rfc/rfc6785.txt) | IMAPSIEVE=\* | no | no | no | no | no | no | no | no | no | v2.2 (plugin) | no | no | no | no | no | no | no | no | no | no |
| 6851 | [IMAP MOVE Extension](http://www.ietf.org/rfc/rfc6851.txt) | MOVE | no | 3.0 | no | no | no | no | no | v2.5 | no | v2.2 | yes | no | v16.0 | no | no | yes | no | no | yes | no |
| 6855 | [IMAP Support for UTF-8](http://www.ietf.org/rfc/rfc6855.txt) | UTF8=\* | no | no | no | no | no | no | no | v3.12 | no | no | no | no | no | no | no | no | no | no | no | no |
| 7162 | [IMAP Extensions: Quick Flag Changes Resynchronization (CONDSTORE) and Quick Mailbox Resynchronization (QRESYNC)](http://www.ietf.org/rfc/rfc7162.txt) | CONDSTORE <sup>(L)</sup> | no | yes | yes | no | no | no | no | v2.3 | no | v1.2 | yes | no | yes | no | no | no | v7.0 | no | yes | yes |
| 7162 | [IMAP Extensions: Quick Flag Changes Resynchronization (CONDSTORE) and Quick Mailbox Resynchronization (QRESYNC)](http://www.ietf.org/rfc/rfc7162.txt) | QRESYNC <sup>(L)</sup> | no | yes | no | no | no | no | no | v2.4 | no | v1.2 | no | no | yes | no | no | no | v7.0 | no | no | yes |
| 7377 | [IMAP4 Multimailbox SEARCH Extension](https://www.rfc-editor.org/rfc/rfc7377.txt) | MULTISEARCH | no | no | no | no | no | no | no | v3.8 | no | no | no | no | no | no | no | no | v8.0 | no | no | no |
| 7888 | [IMAP4 Non-synchronizing Literals](https://www.rfc-editor.org/rfc/rfc7888.txt) | LITERAL+ <sup>(L)</sup> | yes | yes | yes | yes | no | yes | no | v1.5 | no | v1.0 | yes | no | yes | yes | no | yes | yes | yes | yes | yes |
| 7888 | [IMAP4 Non-synchronizing Literals](https://www.rfc-editor.org/rfc/rfc7888.txt) | LITERAL- | no | no | no | no | no | no | no | v3.4 | no | v2.3 | no | no | no | no | no | no | no | no | no | no |
| 7889 | [The IMAP APPENDLIMIT Extension](https://www.rfc-editor.org/rfc/rfc7889.txt) | APPENDLIMIT | no | no | no | no | no | no | no | v3.6 | no | no | no | no | no | no | no | no | no | no | no | no |
| 8437 | [IMAP UNAUTHENTICATE Extension for Connection Reuse](https://www.rfc-editor.org/rfc/rfc8437.txt) | UNAUTHENTICATE | no | no | no | no | no | no | no | v3.2 | no | no | no | no | no | no | no | no | no | no | no | no |
| 8438 | [IMAP Extension for STATUS=SIZE](https://www.rfc-editor.org/rfc/rfc8438.txt) | STATUS=SIZE | no | no | no | no | no | no | no | v3.2 | no | 2.3.10 | no | no | no | no | no | no | no | no | no | no |
| 8440 | [IMAP4 Extension for Returning MYRIGHTS Information in Extended LIST](https://www.rfc-editor.org/rfc/rfc8440.txt) | LIST-MYRIGHTS | no | no | no | no | no | no | no | v3.2 | no | no | no | no | no | no | no | no | no | no | no | no |
| 8457 | [IMAP "\$Important" Keyword and "\Important" Special-Use Attribute](https://www.rfc-editor.org/rfc/rfc8457.txt) | \- | no | no | no | no | no | no | no | no | no | 2.3.10 | no | no | no | no | no | no | no | no | no | no |
| 8474 | [IMAP Extension for Object Identifiers](https://www.rfc-editor.org/rfc/rfc8474.txt) | OBJECTID | no | no | no | no | no | no | no | v3.6 | no | no | no | no | no | no | no | no | no | no | no | no |
| 8508 | [IMAP REPLACE Extension](https://www.rfc-editor.org/rfc/rfc8508.txt) | REPLACE | no | no | no | no | no | no | no | v3.10 | no | no | no | no | no | no | no | no | no | no | no | no |
| 8514 | [Internet Message Access Protocol (IMAP) - SAVEDATE Extension](https://www.rfc-editor.org/rfc/rfc8514.txt) | SAVEDATE | no | no | no | no | no | no | no | v3.6 | no | 2.3.11 | no | no | no | no | no | no | no | no | no | no |
| 8970 | [IMAP4 Extension: Message Preview Generation](https://www.rfc-editor.org/rfc/rfc8970.txt) | PREVIEW | no | no | no | no | no | no | no | no | no | 2.3.15 | no | no | no | no | no | no | no | no | no | no |
| 9208 | [IMAP QUOTA Extension](https://www.rfc-editor.org/rfc/rfc9208.txt) | QUOTA= | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no |
| 9208 | [IMAP QUOTA Extension](https://www.rfc-editor.org/rfc/rfc9208.txt) | QUOTASET | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no |
| 9394 | [IMAP PARTIAL Extension for Paged SEARCH and FETCH](https://www.rfc-editor.org/rfc/rfc9394.txt) | PARTIAL | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no |
| 9585 | [IMAP Response Code for Command Progress Notifications](https://www.rfc-editor.org/rfc/rfc9585.txt) | INPROGRESS | no | no | no | no | no | no | no | no | no | 2.4.0 | no | no | no | no | no | no | no | no | no | no |
| 9586 | [IMAP Extension for Using and Returning Unique Identifiers (UIDs) Only](https://www.rfc-editor.org/rfc/rfc9586.txt) | UIDONLY | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no |
| 9590 | [IMAP Extension for Returning Mailbox METADATA in Extended LIST](https://www.rfc-editor.org/rfc/rfc9590.txt) | LIST-METADATA | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no |
| 9698 | [The JMAPACCESS Extension for IMAP](https://www.rfc-editor.org/rfc/rfc9698.txt) | JMAPACCESS | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no | no |

[](https://www.rfc-editor.org/info/rfc8438)

- **(L)** Required for [LEMONADE
  profile](http://www.ietf.org/rfc/rfc5550.txt).

See also [servers' compliancy
status](https://dovecot.github.io/imaptest/compliancy.html).
