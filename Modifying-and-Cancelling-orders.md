# Modifying and cancelling orders

> **Superseded 2026-08-14.** This page was a fragment of Python 2 script with
> no surrounding explanation. Both operations are now documented, with their
> rules and their real output, in the Usage walkthrough:
>
> - **[Cancelling](Usage-walkthrough#cancelling)** — every way of naming an
>   order that cannot be cancelled raises rather than silently doing nothing,
>   and commission already charged is not refunded.
> - **[Modifying, and the priority rule](Usage-walkthrough#modifying-and-the-priority-rule)**
>   — a price change or a quantity increase costs time priority; a pure
>   quantity decrease does not. A modify that crosses matches immediately.
