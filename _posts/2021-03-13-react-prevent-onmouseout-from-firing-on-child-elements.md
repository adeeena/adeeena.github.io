---
layout: post
title: React - Prevent onmouseout from firing on child elements
categories:
- React
tags:
- React
- Mouse events
source_repo: adeeena/adena-work-blog
source_url: https://blog.adena.dev/blog/react-prevent-onmouseout-from-firing-on-child-elements
show_date: true
image: /images/blog/087/simona-sergi-x0VqbsCaFlw-unsplash.jpg
description: 'Given the following: render() { const onMouseOver = (event) = { this.setState({
  isHovering: true }); }; const onMouseOut = (event) = { this.setState({ isHovering:
  false }); }; const open = this.state.isHovering ? true : '
excerpt: 'Given the following: render() { const onMouseOver = (event) = { this.setState({
  isHovering: true }); }; const onMouseOut = (event) = { this.setState({ isHovering:
  false }); }; const open = this.state.isHovering ? true : '
---

{% raw %}
Given the following:

>     render() {
>     
>       const onMouseOver = (event) => {
>         this.setState({ isHovering: true });
>       };
>     
>       const onMouseOut = (event) => {
>         this.setState({ isHovering: false });
>       };
>     
>       const open = this.state.isHovering ? true : false;
>     
>       return (
>         <Nav className={styles.TopNav} bsStyle="pills" activeKey={1}>
>           <NavDropdown
>             className={dropDownClasses}
>             eventKey={1}
>             open={open}
>             title="Cards"
>             id="nav-dropdown"
>             onMouseEnter={onMouseOver}
>             onMouseOut={onMouseOut}>
>             <MenuItem eventKey="1.1">Action</MenuItem>
>             <MenuItem eventKey="1.2">Another action</MenuItem>
>           </NavDropdown>
>           <NavItem className={styles.navLink} eventKey={2}>Blog</NavItem>
>         </Nav>
>       );

How do I prevent `onMouseOut` firing when the mouse is over a child of `NavDropdown`?

Can I detect if I am over a child in `onMouseOut`?



### Solution
This is not React specific. `mouseover` and `mouseout` events bubble, so the handler also triggers for children of the element. `mouseenter` and `mouseleave` don't bubble.

So you should listen to `mouseleave` instead.

### Source
[StackOverflow - https://stackoverflow.com/questions/34071798/prevent-onmouseout-from-firing-on-child-elements](https://stackoverflow.com/questions/34071798/prevent-onmouseout-from-firing-on-child-elements)

[Archive - https://archive.ph/fqLVu](https://archive.ph/fqLVu)
{% endraw %}
