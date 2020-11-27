@charset "UTF-8";
.rd-navbar-wrap, .rd-navbar-static.rd-navbar--is-clone, .rd-navbar-fixed .rd-navbar-collapse, .rd-navbar-fixed .rd-navbar-collapse:before, .rd-navbar-fixed .rd-navbar-nav-wrap, .rd-navbar-fixed .rd-navbar-submenu, .rd-navbar-fixed .rd-navbar-submenu-toggle {
  transition: 0.3s all cubic-bezier(0.785, 0.135, 0.15, 0.86); }

.rd-navbar, .rd-navbar.rd-navbar--is-clone {
  display: none; }

.rd-navbar-fixed,
.rd-navbar-static,
.rd-navbar-fullwidth,
.rd-navbar-sidebar {
  display: block; }

/*
*  Mixins
*/
/*
* Buttons
*/
/*
* Price
*/
/*
* Transform Origin
*/
/*
* Transform
*/
/*
* Triangle
*/
/*
* Font Icon
*/
/*
* Clearfix
*/
/*
*  Spinner
*/
/*
* Usefull Functions
*/
/*
* @subsection   RD Navbar Toggles
*/
body._has-modal {
  height: 100%;
  overflow: hidden;
  width: 100%; }
body._has-modal-custom .modal-custom-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  /*background: rgba(0, 0, 0, 0.7);**/
  background: none;
  z-index: 999; }

.modal-custom .action-close,
.modal-popup .action-close,
.modal-slide .action-close {
  position: absolute;
  right: 10px;
  top: 10px;
  transition: 0.3s ease;
  line-height: inherit; }
  .modal-custom .action-close:before,
  .modal-popup .action-close:before,
  .modal-slide .action-close:before {
    content: "";
    display: inline-block;
    font-family: "Material Icons";
    font-weight: 400;
    text-rendering: auto;
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
    transform: translate(0, 0); }
  .modal-custom .action-close:hover,
  .modal-popup .action-close:hover,
  .modal-slide .action-close:hover {
    color: #8aa4c1; }
  .modal-custom .action-close > span,
  .modal-popup .action-close > span,
  .modal-slide .action-close > span {
    display: none; }

.switcher-dropdown3{position: absolute;
  margin: 20px 0 0 0;
  background: #fff;
  width: 108px;}
.modals-overlay {
  z-index: 800;
  bottom: 0;
  left: 0;
  position: fixed;
  right: 0;
  top: 0; }
  .cur_span{padding: 0 5px;}
  .currency_icon{width: 58px;}
  .currency_eur{background: url('/instar/images/Icon-EUR-gray.png') no-repeat left center;width: 20px; height: 20px;float: left;margin-top: -4px;padding: 10px 0 10px 28px;line-height: 5px;}
  .currency_eur:hover{background: url('/instar/images/Icon-EUR-blue.png') no-repeat left center;width: 20px; height: 20px;float: left;margin-top: -4px;padding: 10px 0 10px 28px;line-height: 5px;}
  .currency_hkd{background: url('/instar/images/Icon-HKD-gray.png') no-repeat left center;width: 20px; height: 20px;float: left;margin-top: -4px;padding: 10px 0 10px 28px;line-height: 5px;}
  .currency_hkd:hover{background: url('/instar/images/Icon-HKD-blue.png') no-repeat left center;width: 20px; height: 20px;float: left;margin-top: -4px;padding: 10px 0 10px 28px;line-height: 5px;}
  .currency_usd{background: url('/instar/images/Icon-USD-gray.png') no-repeat left center;width: 20px; height: 20px;float: left;margin-top: -4px;padding: 10px 0 10px 28px;line-height: 5px;}
  .currency_usd:hover{background: url('/instar/images/Icon-USD-blue.png') no-repeat left center;width: 20px; height: 20px;float: left;margin-top: -4px;padding: 10px 0 10px 28px;line-height: 5px;}

  .currency_li_eur{background: url('/instar/images/Icon-EUR-gray.png') no-repeat  20px;width: 108px; line-height: 25px;padding: 24px 0 0 50px;}
  .currency_li_eur:hover{background: url('/instar/images/Icon-EUR-blue.png') #f2f4f5 no-repeat  20px;width: 108px; line-height: 25px;padding: 24px 0 0 50px;}
  .currency_li_hkd{background: url('/instar/images/Icon-HKD-gray.png') no-repeat  20px;width: 108px; line-height: 25px;padding: 24px 0 0 50px;}
  .currency_li_hkd:hover{background: url('/instar/images/Icon-HKD-blue.png') #f2f4f5 no-repeat  20px;width: 108px; line-height: 25px;padding: 24px 0 0 50px;}
.switcher-dropdown3 li:hover a{color: #00afec;}
  .currency_li_usd{background: url('/instar/images/Icon-USD-gray.png') no-repeat  20px;width: 108px; line-height: 25px;padding: 24px 0 0 50px;}
  .currency_li_usd:hover{background: url('/instar/images/Icon-USD-blue.png') no-repeat #f2f4f5 20px;width: 108px; line-height: 25px;padding: 24px 0 0 50px;}

  .view_english{background: url('/instar/images/IN-english.png') no-repeat;top: -1px !important;width: 20px; height: 18px;display: block;float: left;}
  .view_german{background: url('/instar/images/IN-german.png') no-repeat;top: -1px !important;width: 20px; height: 18px;display: block;float: left;}
.view_li_german{background: url('/instar/images/IN-german.png') no-repeat;margin: 23px 10px 0 20px;width: 20px; height: 18px;display: block;float: left;}
.view_li_english{background: url('/instar/images/IN-english.png') no-repeat;margin: 23px 10px 0 20px;width: 20px; height: 18px;display: block;float: left;}
.decrease-cart-item{background: url('/instar/images/IN-cart-black.png') no-repeat;width: 16px; height: 16px;margin: 0 10px 0 0;}
.subtract-cart-item-disabled{background: url('/instar/images/IN-cart-gray.png') no-repeat;width: 16px; height: 16px;margin: 0 10px 0 0;}
.increase-cart-item{background: url('/instar/images/IN-cart-plus.png') no-repeat;width: 16px; height: 16px;margin: 0 0 0 10px;}
.modal-slide,
.modal-popup {
  bottom: 0;
  left: 0 !important;
  position: fixed;
  right: 0;
  top: 0;
  visibility: hidden;
  pointer-events: none; }
  .modal-slide._show,
  .modal-popup._show {
    pointer-events: auto;
    visibility: visible;
    background: rgba(255, 255, 255, 0.65); }
    .modal-slide._show .modal-inner-wrap,
    .modal-popup._show .modal-inner-wrap {
      position: relative;
      -webkit-transform: translate(0, 0);
      transform: translate(0, 0); }
  .modal-slide .modal-inner-wrap,
  .modal-popup .modal-inner-wrap {
    padding: 15px;
    background-color: #fff;
    box-shadow: 0 0 12px 2px rgba(0, 0, 0, 0.35);
    opacity: 1; }

.modal-slide {
  left: auto;
  z-index: 1000; }
  .modal-slide._show .modal-inner-wrap {
    transform: translateX(0); }
  .modal-slide .modal-inner-wrap {
    height: 100%;
    overflow-y: auto;
    position: static;
    transform: translateX(100%);
    transition: transform .3s ease-in-out;
    width: 270px; }
  .modal-slide._inner-scroll .modal-inner-wrap {
    overflow-y: visible;
    display: flex;
    flex-direction: column; }
  .modal-slide._inner-scroll .modal-header,
  .modal-slide._inner-scroll .modal-footer {
    flex-grow: 0;
    flex-shrink: 1; }
  .modal-slide._inner-scroll .modal-content {
    overflow-y: auto; }
  .modal-slide._inner-scroll .modal-footer {
    margin-top: auto; }
  .modal-slide .modal-header,
  .modal-slide .modal-content,
  .modal-slide .modal-footer {
    padding: 0 8px 8px; }
  .modal-slide .modal-header {
    padding-bottom: 10px;
    padding-top: 10px; }

.modal-popup {
  left: 0;
  display: block;
  overflow-y: auto;
  z-index: 1000; }
  .modal-popup._show .modal-inner-wrap {
    opacity: 1;
    transform: scale(1);
    transition-delay: .3s; }
  .modal-popup .modal-inner-wrap {
    box-sizing: border-box;
    height: auto;
    left: 0;
    margin: 10vh auto;
    position: absolute;
    right: 0;
    opacity: 0;
    transform: scale(0);
    transition: 0.3s ease;
    display: flex;
    flex-direction: column;
    width: 75%; }
  .modal-popup._inner-scroll {
    overflow-y: visible; }
    .ie10 .modal-popup._inner-scroll, .ie9 .modal-popup._inner-scroll {
      overflow-y: auto; }
    .modal-popup._inner-scroll .modal-inner-wrap {
      max-height: 90%; }
      .ie10 .modal-popup._inner-scroll .modal-inner-wrap, .ie9 .modal-popup._inner-scroll .modal-inner-wrap {
        max-height: none; }
    .modal-popup._inner-scroll .modal-content {
      overflow-y: auto; }
  .modal-popup .modal-header,
  .modal-popup .modal-content,
  .modal-popup .modal-footer {
    padding-left: 16px;
    padding-right: 16px; }
  .modal-popup .modal-header,
  .modal-popup .modal-footer {
    flex-grow: 0;
    flex-shrink: 1; }
  .modal-popup .modal-header {
    padding-bottom: 16px;
    padding-top: 16px; }
  .modal-popup .modal-title {
    padding-bottom: 8px;
    border-bottom: 1px solid #ebebeb;
    margin-bottom: 16px; }
  .modal-popup .modal-footer {
    margin-top: auto;
    padding-bottom: 16px;
    padding-top: 16px; }
  .modal-popup .modal-footer-actions {
    text-align: right; }
  .modal-popup.confirm .modal-inner-wrap {
    left: 50%;
    margin-left: -350px;
    width: 700px; }
    @media (max-width: 702px) {
      .modal-popup.confirm .modal-inner-wrap {
        left: 5vw;
        max-width: 90vw;
        margin-left: 0; } }
  .modal-popup.confirm .modal-footer {
    text-align: right; }
  .modal-popup._image-box .modal-inner-wrap {
    margin: 5rem auto;
    max-width: 78rem;
    position: static; }
  .modal-popup._image-box .thumbnail-preview {
    padding-bottom: 4rem;
    text-align: center; }
    .modal-popup._image-box .thumbnail-preview .thumbnail-preview-image-block {
      border: 1px solid #ebebeb;
      margin: 0 auto 2rem;
      max-width: 58rem;
      padding: 2rem; }
    .modal-popup._image-box .thumbnail-preview .thumbnail-preview-image {
      max-height: 54rem; }

@media (max-width: 768px) {
  .custom-slide {
    bottom: 0;
    left: 0;
    position: fixed;
    right: 0;
    top: 0;
    visibility: hidden;
    pointer-events: none;
    left: auto;
    z-index: 1000; }
    .custom-slide._show {
      pointer-events: auto;
      visibility: visible;
      background: rgba(255, 255, 255, 0.65); }
      .custom-slide._show .modal-inner-wrap {
        position: relative;
        -webkit-transform: translate(0, 0);
        transform: translate(0, 0); }
    .custom-slide .modal-inner-wrap {
      padding: 15px;
      background-color: #fff;
      box-shadow: 0 0 12px 2px rgba(0, 0, 0, 0.35);
      opacity: 1; }
    .custom-slide._show .modal-inner-wrap {
      transform: translateX(0); }
    .custom-slide .modal-inner-wrap {
      height: 100%;
      overflow-y: auto;
      position: static;
      transform: translateX(100%);
      transition: transform .3s ease-in-out;
      width: 270px; }
    .custom-slide._inner-scroll .modal-inner-wrap {
      overflow-y: visible;
      display: flex;
      flex-direction: column; }
    .custom-slide._inner-scroll .modal-header,
    .custom-slide._inner-scroll .modal-footer {
      flex-grow: 0;
      flex-shrink: 1; }
    .custom-slide._inner-scroll .modal-content {
      overflow-y: auto; }
    .custom-slide._inner-scroll .modal-footer {
      margin-top: auto; }
    .custom-slide .modal-header,
    .custom-slide .modal-content,
    .custom-slide .modal-footer {
      padding: 0 8px 8px; }
    .custom-slide .modal-header {
      padding-bottom: 10px;
      padding-top: 10px; }
    .custom-slide._show {
      -webkit-overflow-scrolling: touch;
      overflow-y: auto;
      overflow-x: hidden; }
    .custom-slide .modal-inner-wrap {
      box-sizing: border-box;
      height: auto;
      min-height: 100%; }

  body._has-modal-custom {
    height: 100vh;
    overflow: hidden;
    width: 100vw; }

  .modal-custom .action-close,
  .modal-popup .action-close,
  .modal-slide .action-close {
    display: block; } }
@media print {
  .modal-popup {
    display: none;
    visibility: hidden;
    opacity: 0; } }
.field {
  position: relative;padding: 8px 0;}
  .field.additional, .field.choice {
    margin-bottom: 0; }
  .field.note {}
  .field .control input {
    background: #f5f5f5; }
  .field.custom-label {
    padding: 8px 0;
    transition: 0.3s ease; }
    .field.custom-label .label {
      position: absolute;
      z-index: 2;
      top: 18px;
      left: 19px;
      pointer-events: none;
      transition: 0.3s ease;
      transform-origin: 0 0; }
    .field.custom-label.focus .label {
      top: 9px;
      transform: scale(0.7); }
    .field.custom-label.focus.required .label {
      color: #d73105; }
      .field.custom-label.focus.required .label:after {
        display: none; }
  .field .checkbox {
    margin: .75rem .5rem 0 0; }
  .field .field-tooltip-action {
    outline: none !important; }
  .field.required div.mage-error {
    position: absolute;
    left: 0;
    font-size: 14px;}
  .field.required .control {
    position: relative; }
    .field.required .control._with-tooltip input.input-text + div.mage-error {
      /**top: auto;**/
      bottom: 1rem; }
    .field.required .control .field-tooltip.toggle {
      top: -22px; }
  .field.required input.input-text {
    transition: margin-bottom 0.3s ease; }
    .field.required input.input-text.mage-error {
      margin-bottom: 20px; }
    .field.required input.input-text#password.mage-error {
      margin-bottom: 30px; }
  .field.required.comment textarea.input-text.mage-error {
    margin-bottom: 30px; }

.fieldset .actions-toolbar {
  padding: 16px 0 0 20px; }
.field.required > .label::after,
.field._required > .label::after,
.fieldset > .field.required > .label::after,
.fieldset > .fields > .field.required > .label::after {
  color: #d73105;
  content: "";
  font-size: 12px;
  margin: 0 0 0 5px; }

.legend,
legend {
  font-size: 1rem;
  font-weight: 600; }
  .legend + br,
  legend + br {
    display: none; }

.control .nested {
  margin-top: 1rem; }
  .control .nested .field {
    margin-bottom: 0; }

.input-text,
input[type="text"],
input[type="email"],
input[type="password"],
input[type="number"],
select,
textarea {
  display: block;
  width: 100%;
  padding: 13px 18px;
  /**min-height: 2em;**/
  vertical-align: baseline;
  background: #FAFAFA !important;border-radius: 10px;
  border: 1px solid #ebebeb; }
  .input-text.mage-error,
  input[type="text"].mage-error,
  input[type="email"].mage-error,
  input[type="password"].mage-error,
  input[type="number"].mage-error,
  select.mage-error,
  textarea.mage-error {
    border-color: red;
    font-style: normal; }
  .input-text::-webkit-input-placeholder,
  input[type="text"]::-webkit-input-placeholder,
  input[type="email"]::-webkit-input-placeholder,
  input[type="password"]::-webkit-input-placeholder,
  input[type="number"]::-webkit-input-placeholder,
  select::-webkit-input-placeholder,
  textarea::-webkit-input-placeholder {
    opacity: 1;
    transition: opacity 0.3s ease; }
  .input-text::-moz-placeholder,
  input[type="text"]::-moz-placeholder,
  input[type="email"]::-moz-placeholder,
  input[type="password"]::-moz-placeholder,
  input[type="number"]::-moz-placeholder,
  select::-moz-placeholder,
  textarea::-moz-placeholder {
    opacity: 1;
    transition: opacity 0.3s ease; }
  .input-text:-moz-placeholder,
  input[type="text"]:-moz-placeholder,
  input[type="email"]:-moz-placeholder,
  input[type="password"]:-moz-placeholder,
  input[type="number"]:-moz-placeholder,
  select:-moz-placeholder,
  textarea:-moz-placeholder {
    opacity: 1;
    transition: opacity 0.3s ease; }
  .input-text:-ms-input-placeholder,
  input[type="text"]:-ms-input-placeholder,
  input[type="email"]:-ms-input-placeholder,
  input[type="password"]:-ms-input-placeholder,
  input[type="number"]:-ms-input-placeholder,
  select:-ms-input-placeholder,
  textarea:-ms-input-placeholder {
    opacity: 1;
    transition: opacity 0.3s ease; }
  .input-text:focus::-webkit-input-placeholder,
  input[type="text"]:focus::-webkit-input-placeholder,
  input[type="email"]:focus::-webkit-input-placeholder,
  input[type="password"]:focus::-webkit-input-placeholder,
  input[type="number"]:focus::-webkit-input-placeholder,
  select:focus::-webkit-input-placeholder,
  textarea:focus::-webkit-input-placeholder {
    opacity: .5;
    transition: opacity 0.3s ease; }
  .input-text:focus::-moz-placeholder,
  input[type="text"]:focus::-moz-placeholder,
  input[type="email"]:focus::-moz-placeholder,
  input[type="password"]:focus::-moz-placeholder,
  input[type="number"]:focus::-moz-placeholder,
  select:focus::-moz-placeholder,
  textarea:focus::-moz-placeholder {
    opacity: .5;
    transition: opacity 0.3s ease; }
  .input-text:focus:-moz-placeholder,
  input[type="text"]:focus:-moz-placeholder,
  input[type="email"]:focus:-moz-placeholder,
  input[type="password"]:focus:-moz-placeholder,
  input[type="number"]:focus:-moz-placeholder,
  select:focus:-moz-placeholder,
  textarea:focus:-moz-placeholder {
    opacity: .5;
    transition: opacity 0.3s ease; }
  .input-text:focus:-ms-input-placeholder,
  input[type="text"]:focus:-ms-input-placeholder,
  input[type="email"]:focus:-ms-input-placeholder,
  input[type="password"]:focus:-ms-input-placeholder,
  input[type="number"]:focus:-ms-input-placeholder,
  select:focus:-ms-input-placeholder,
  textarea:focus:-ms-input-placeholder {
    opacity: .5;
    transition: opacity 0.3s ease; }

html.mobile select {
  width: auto;
  box-sizing: content-box; }

textarea {
  max-width: 100%; }

p.required {
  color: #d73105; }
.form-inline {
  display: -ms-flexbox;
  display: -webkit-flex;
  display: flex; }
  .form-inline .control input,
  .form-inline .control select,
  .form-inline .control textarea {
    width: auto; }

.radio,
input[type="checkbox"],
input[type="radio"] {
  display: inline-block;
  width: auto; }
.checkout-agreement button.action{
  width: 560px;
    position: relative;
    top: -4px;
    left: 5px;
    height: 90px;
    padding: 0 !important;
    overflow: hidden;
    border-radius: 0;font-size: 14px;
    color: #00afec !important;
}

.field.choice {
  position: relative; }
  .field.choice > input[type=checkbox],
  .field.choice > input[type=radio] {
    position: absolute;
    z-index: -1;
    opacity: 0; }
  .field.choice > input[type=checkbox] + .label:before,
  .field.choice > input[type=radio] + .label:before {
    display: inline-block;
    font-size: 16px;
    line-height: 18px;
    width: 18px;
    height: 18px;
    font-family: "Material Icons";
    font-style: normal;
    vertical-align: baseline;
    text-align: center;
    padding-right: 3px; }
  .field.choice > input[type=checkbox] + .label span,
  .field.choice > input[type=radio] + .label span {
    display: inline-block; margin-top: 2px;}
  .field.choice > input[type=checkbox] + .label:before {
    content: "\e835"; margin: 0 0 0 23px;}
  .field.choice > input[type=checkbox]:checked + .label:before {
    content: "\e834"; color: #0275FF;}
  .field.choice > input[type=checkbox]:disabled:checked + .label:before {
    content: "\e834";
    pointer-events: none;
    opacity: .6; }
  .field.choice > input[type=radio] + .label:before {
    content: '\e836'; }
  .field.choice > input[type=radio]:checked + .label:before {
    content: "\e837"; }
  .field.choice > input[type=checkbox]:disabled:checked + .label:before {
    content: "\e837";
    pointer-events: none;
    opacity: .6; }
  .field.choice > input[type=checkbox]:disabled + .label:before,
  .field.choice > input[type=radio]:disabled + .label:before {
    pointer-events: none;
    opacity: .6; }

.mage-error:not(input):not(textarea) {
  font-size: .8rem;
  line-height: 1.2rem;
  position: absolute;
    width: 115%;
    color: red;
    left: 200px;}
.sku{padding: 0 0 15px 0;color: #666;font-family: Arial-BoldMT;font-size: 16px;font-weight: normal;}
.info_address_dd2{padding: 0 0 0 20px;}
.owl-item{overflow: hidden;}
.contact .fieldset > .row {
  margin-right: auto;
  margin-left: auto; }
  @media (min-width: 480px) {
    .contact .fieldset > .row {
      -webkit-justify-content: space-between;
      -ms-flex-pack: justify;
      justify-content: space-between; }
      .contact .fieldset > .row > [class*="col-"] {
        -webkit-flex-basis: 32%;
        -ms-flex-preferred-size: 32%;
        flex-basis: 32%;
        max-width: 32%; } }
.contact * + .actions-toolbar {
  margin-top: 10px; }

table.table {
  width: 100%; }
  table.table tr.row {
    display: table-row;
    margin: 0; }
    table.table tr.row .col {
      padding-right: 0; }
  table.table th, table.table td {
    padding: 10px; }
    .orders-history .table-order-items, .orders-recent .table-order-items{text-align: left;}
    table.table th:first-child, table.table td:first-child {
      border-left: none; padding-left: 0;}
    @media (min-width: 768px) {
      table.table th, table.table td {} }
  table.table thead th {color: #666;
    border-top: solid 1px #ebebeb;
    border-bottom: solid 1px #ebebeb; }
  @media (min-width: 768px) {
    table.table tbody tr:nth-child(odd) {}
      table.table tbody tr:nth-child(odd):first-child:last-child {
        background: transparent; } }
  @media (max-width: 767px) {
    table.table th {
      display: none; }
    table.table td {
      width: 100%;
      padding: 10px 0;
      display: block; }
      table.table td:before {
        font-weight: bold;
        display: block;
        border-bottom: solid 1px #ebebeb;
        content: attr(data-th);
        margin-bottom: 10px; }
      table.table td:first-child {
        background: #f2f2f2; } }
table.table-bordered {
  border-top: 2px solid #dd2b35;
  border-left: 1px solid #ebebeb; }
  table.table-bordered th,
  table.table-bordered td {
    border-right: 1px solid #ebebeb;
    border-bottom: 1px solid #ebebeb; }
table.data-table {
  width: 100%; }
  table.data-table th,
  table.data-table td {
    padding: 20px;
    vertical-align: middle; }
  table.data-table th {
    background: #f2f2f2;
    text-transform: uppercase;
    color: #011327; }

/*
* @subsection   RD Navbar
*
* @description  Describes style declarations for RD Navbar extension
*/
.rd-navbar-wrap, .rd-navbar-static.rd-navbar--is-clone, .rd-navbar-fixed .rd-navbar-collapse, .rd-navbar-fixed .rd-navbar-collapse:before, .rd-navbar-fixed .rd-navbar-nav-wrap, .rd-navbar-fixed .rd-navbar-submenu, .rd-navbar-fixed .rd-navbar-submenu-toggle {
  transition: 0.3s all cubic-bezier(0.785, 0.135, 0.15, 0.86); }

.rd-navbar, .rd-navbar.rd-navbar--is-clone {
  display: none; }

.rd-navbar-fixed,
.rd-navbar-static,
.rd-navbar-fullwidth,
.rd-navbar-sidebar {
  display: block; }

/*
*  Mixins
*/
/*
* Buttons
*/
/*
* Price
*/
/*
* Transform Origin
*/
/*
* Transform
*/
/*
* Triangle
*/
/*
* Font Icon
*/
/*
* Clearfix
*/
/*
*  Spinner
*/
/*
* Usefull Functions
*/
/*
* @subsection   RD Navbar Toggles
*/
.rd-navbar-wrap, .rd-navbar-static.rd-navbar--is-clone, .rd-navbar-fixed .rd-navbar-collapse, .rd-navbar-fixed .rd-navbar-collapse:before, .rd-navbar-fixed .rd-navbar-nav-wrap, .rd-navbar-fixed .rd-navbar-submenu, .rd-navbar-fixed .rd-navbar-submenu-toggle {
  transition: 0.3s all cubic-bezier(0.785, 0.135, 0.15, 0.86); }

.rd-navbar, .rd-navbar.rd-navbar--is-clone {
  display: none; }

.rd-navbar-fixed,
.rd-navbar-static,
.rd-navbar-fullwidth,
.rd-navbar-sidebar {
  display: block; }

.rd-navbar--no-transition, .rd-navbar--no-transition * {
  transition: none !important; }

.rd-navbar-outer {
  color: #292929;
  background: #fff; }

.rd-navbar-collapse,
.rd-navbar-collapse-toggle {
  display: none; }
  .rd-navbar-collapse .switcher.currency,
  .rd-navbar-collapse .switcher.language,
  .rd-navbar-collapse-toggle .switcher.currency,
  .rd-navbar-collapse-toggle .switcher.language {
    display: none; }

.rd-navbar-fixed-linked body {
  padding-top: 56px; }

.rd-navbar-nav,
.rd-navbar-toggle {
  display: none; }

.rd-navbar-brand {
  display: none;
  color: #fff; }

/*
* @subsection   RD Navbar Static
*
* @description  Describes style declarations for RD Navbar in static mode
*/
.rd-navbar-static {
  border-bottom: 1px solid #ebebeb; }
  .rd-navbar-static .rd-navbar-nav-wrap,
  .rd-navbar-static .rd-navbar-search-wrap {
    display: table-cell;
    vertical-align: middle; }
  .rd-navbar-static .rd-navbar-nav-wrap {
    width: 100%; }
  .rd-navbar-static.rd-navbar--is-clone {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    display: block;
    transform: translateY(-105%);
    z-index: 20; }
    .rd-navbar-static.rd-navbar--is-clone .rd-navbar-panel {
      display: none; }
    .rd-navbar-static.rd-navbar--is-clone.rd-navbar--is-stuck {
      transform: translateY(0); }
  .rd-navbar-static.rd-navbar--is-stuck {
    /**position: fixed;**/
    left: 0;
    top: 0;
    right: 0;
    z-index: 20; }
    .rd-navbar-static.rd-navbar--is-stuck .page-header__panel {
      display: none; }
    .rd-navbar-static.rd-navbar--is-stuck .page-header__content {
      padding-top: 5px;
      padding-bottom: 5px; }
  .rd-navbar-static .rd-navbar-inner {
    max-width: 1200px;
    padding-left: 15px;
    padding-right: 15px;
    margin-left: auto;
    margin-right: auto; }
  .rd-navbar-static .rd-navbar-collapse {
    display: block;
    float: right;
    margin-left: -15px;
    margin-top: 0; }
    .rd-navbar-static .rd-navbar-collapse li {
      display: inline-block;
      margin-left: 30px;
      font-weight: 300;
      font-size: 12px; }
      .rd-navbar-static .rd-navbar-collapse li a {
        color: #808080; }
        .rd-navbar-static .rd-navbar-collapse .wishlist {
          background: url("/instar/images/IN-mywish-gray.png") no-repeat;
          width: 149px;
          height: 18px;
          text-indent: 30px;
          line-height: 18px; }
          .rd-navbar-static .rd-navbar-collapse .wishlist:hover {
            background: url("/instar/images/IN-mywish-blue.png") no-repeat;
            width: 149px;
            height: 18px;
            text-indent: 30px;
            line-height: 18px; }
            .rd-navbar-static .rd-navbar-collapse li:nth-child(1) {
              background: url("/instar/images/IN-account-gray.png") no-repeat;
              width: 95px;
              height: 18px;
              text-indent: 30px;
              line-height: 18px; }
              .rd-navbar-static .rd-navbar-collapse li:nth-child(1):hover {
                background: url("/instar/images/IN-account-blue.png") no-repeat;
                width: 95px;
                height: 18px;
                text-indent: 30px;
                line-height: 18px; }
                .rd-navbar-static .rd-navbar-collapse li:nth-child(4) {
                  background: url("/instar/images/IN-signup-gray.png") no-repeat;
                  width: 75px;
                  height: 18px;
                  text-indent: 30px;
                  line-height: 18px; }
                  .rd-navbar-static .rd-navbar-collapse li:nth-child(4):hover {
                    background: url("/instar/images/IN-signup-blue.png") no-repeat;
                    width: 75px;
                    height: 18px;
                    text-indent: 30px;
                    line-height: 18px; }
            .rd-navbar-static .rd-navbar-collapse .authorization-link {
              background: url("/instar/images/IN-login-gray.png") no-repeat;
              width: 80px;
              height: 18px;
              text-indent: 30px;
              line-height: 18px; }
              .rd-navbar-static .rd-navbar-collapse .authorization-link:hover {
                background: url("/instar/images/IN-login-blue.png") no-repeat;
                width: 80px;
                height: 18px;
                text-indent: 30px;
                line-height: 18px; }
        .rd-navbar-static .rd-navbar-collapse li a:hover, .rd-navbar-static .rd-navbar-collapse li a:focus {
          color: #00AFEC; }
      @media (min-width: 992px) and (max-width: 1199px) {
        .rd-navbar-static .rd-navbar-collapse li {
          font-size: 10px; } }
    .rd-navbar-static .rd-navbar-collapse .header.links .link.compare span:before, .rd-navbar-static .rd-navbar-collapse .header.links .link.compare span:after, .rd-navbar-static .rd-navbar-collapse .header.links .link.wishlist span:before, .rd-navbar-static .rd-navbar-collapse .header.links .link.wishlist span:after {
      position: relative;
      top: 0; }
    .rd-navbar-static .rd-navbar-collapse .header.links .link.compare span:before, .rd-navbar-static .rd-navbar-collapse .header.links .link.wishlist span:before {
      content: '('; }
    .rd-navbar-static .rd-navbar-collapse .header.links .link.compare span:after, .rd-navbar-static .rd-navbar-collapse .header.links .link.wishlist span:after {
      content: ')'; }
  .rd-navbar-static .rd-navbar-panel {
    padding: 0; width: 1200px;
    margin: 0 auto;}
    .rd-navbar-static .rd-navbar-panel:before, .rd-navbar-static .rd-navbar-panel:after {
      display: table;
      content: "";
      line-height: 0; }
    .rd-navbar-static .rd-navbar-panel:after {
      clear: both; }
  .rd-navbar-static .rd-navbar-brand {
    display: inline-block;
    float: left; }
    .rd-navbar-static .rd-navbar-brand > * {
      display: inline-block;
      vertical-align: middle; }
    .rd-navbar-static .rd-navbar-brand > img {
      margin-right: 10px; }
    .rd-navbar-static .rd-navbar-brand > a {
      font-size: 36px;
      line-height: 48px; }
      .rd-navbar-static .rd-navbar-brand > a span {
        display: none; }

        
header.page-header, .rd-navbar-static {
  background: #fff;color: #000;}
  @media (min-width: 768px) {
    header.page-header {
      height: auto;}}
      @media (min-width: 992px) {
        header.page-header {
          height: auto;}}
          @media (min-width: 1200px) {
            header.page-header {
              height: 139px!important;}}
          @media (min-width: 1400px) {
            header.page-header {
              height: 128px !important;margin: 0 0 10px 0;} }

/*
* @subsection   RD Navbar Fixed
*
* @description  Describes style declarations for RD Navbar in fixed mode
*/
.rd-navbar-fixed .rd-navbar-collapse {
  display: block;
  text-align: left;
  position: fixed;
  top: 4px;
  right: 4px;
  color: #fff;
  padding: 48px 15px 15px;
  z-index: 19;
  width: 250px;
  box-shadow: 0 0 0 0 rgba(0, 0, 0, 0.25);
  visibility: hidden;
  overflow: hidden;
  transition: .3s box-shadow ease .2s; }
  .rd-navbar-fixed .rd-navbar-collapse:before {
    content: '';
    position: absolute;
    top: 0;
    right: 0;
    background: #292929;
    width: 48px;
    height: 48px;
    transform: scale(0); }
  .rd-navbar-fixed .rd-navbar-collapse li {
    position: relative;
    opacity: 0;
    transition: .3s all ease 0s; }
  .rd-navbar-fixed .rd-navbar-collapse > li > a {
    display: block;
    padding: 11px 16px; }
    .rd-navbar-fixed .rd-navbar-collapse > li > a:hover {
      background: white; }
  .rd-navbar-fixed .rd-navbar-collapse.active {
    visibility: visible;
    box-shadow: 0 3px 5px 0 rgba(0, 0, 0, 0.25); }
    .rd-navbar-fixed .rd-navbar-collapse.active li {
      transition: .3s all ease .2s;
      opacity: 1; }
    .rd-navbar-fixed .rd-navbar-collapse.active:before {
      background: #292929;
      transform: scale(25); }
  .rd-navbar-fixed .rd-navbar-collapse .switcher.currency,
  .rd-navbar-fixed .rd-navbar-collapse .switcher.language {
    display: block;
    margin: 0;
    line-height: 1; }
    .rd-navbar-fixed .rd-navbar-collapse .switcher.currency .actions .action,
    .rd-navbar-fixed .rd-navbar-collapse .switcher.language .actions .action {
      background: none;
      padding: 0; }
    .rd-navbar-fixed .rd-navbar-collapse .switcher.currency strong,
    .rd-navbar-fixed .rd-navbar-collapse .switcher.language strong {
      font-weight: normal; }
    .rd-navbar-fixed .rd-navbar-collapse .switcher.currency .dropdown .mage-dropdown-dialog,
    .rd-navbar-fixed .rd-navbar-collapse .switcher.language .dropdown .mage-dropdown-dialog {
      position: relative;
      width: 217px;
      padding: 7px 0;
      margin: 0; }
  .rd-navbar-fixed .rd-navbar-collapse .links li {
    display: block;
    margin: 0; }
    .rd-navbar-fixed .rd-navbar-collapse .links li a {
      color: #fff; }
      .rd-navbar-fixed .rd-navbar-collapse .links li a:hover {
        color: #dd2b35; }
.rd-navbar-fixed .rd-navbar-collapse .header.links .link.compare span:before, .rd-navbar-fixed .rd-navbar-collapse .header.links .link.compare span:after, .rd-navbar-fixed .rd-navbar-collapse .header.links .link.wishlist span:before, .rd-navbar-fixed .rd-navbar-collapse .header.links .link.wishlist span:after {
  position: relative;
  top: 0; }
.rd-navbar-fixed .rd-navbar-collapse .header.links .link.compare span:before, .rd-navbar-fixed .rd-navbar-collapse .header.links .link.wishlist span:before {
  content: '('; }
.rd-navbar-fixed .rd-navbar-collapse .header.links .link.compare span:after, .rd-navbar-fixed .rd-navbar-collapse .header.links .link.wishlist span:after {
  content: ')'; }
.rd-navbar-fixed .navigation li.level-top .megamenu-wrapper.rd-navbar-megamenu .level1 > .ui-menu-item > a {
  padding-left: 30px;
  text-transform: uppercase;
  letter-spacing: .02em; }
.rd-navbar-fixed .switcher.currency,
.rd-navbar-fixed .switcher.language {
  display: none; }
.rd-navbar-fixed .rd-navbar-collapse-toggle {
  display: block;
  position: fixed;
  top: 4px;
  right: 4px;
  font-family: "FontAwesome";
  width: 48px;
  height: 48px;
  z-index: 20; }
  .rd-navbar-fixed .rd-navbar-collapse-toggle > span {
    display: inline-block;
    position: relative;
    width: 48px;
    height: 48px;
    font-size: 28px;
    line-height: 48px;
    text-align: center;
    cursor: pointer;
    color: #fff; }
    .rd-navbar-fixed .rd-navbar-collapse-toggle > span:before, .rd-navbar-fixed .rd-navbar-collapse-toggle > span:after {
      transition: .3s ease; }
    .rd-navbar-fixed .rd-navbar-collapse-toggle > span:before, .rd-navbar-fixed .rd-navbar-collapse-toggle > span:after {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%; }
    .rd-navbar-fixed .rd-navbar-collapse-toggle > span:before {
      content: "";
      transform: rotate(0deg) scale(1);
      opacity: 1;color: #000;
      visibility: visible; }
    .rd-navbar-fixed .rd-navbar-collapse-toggle > span:after {
      content: "";
      transform: rotate(-90deg) scale(0);
      opacity: 0;
      visibility: hidden; }
  .rd-navbar-fixed .rd-navbar-collapse-toggle.active > span:before {
    opacity: 0;
    visibility: hidden;
    transform: rotate(90deg) scale(0); }
  .rd-navbar-fixed .rd-navbar-collapse-toggle.active > span:after {
    transform: rotate(0deg) scale(1);
    opacity: 1;
    visibility: visible; }
.rd-navbar-fixed .rd-navbar--has-megamenu .rd-navbar-submenu-toggle {
  display: none; }
.rd-navbar-fixed .rd-navbar-toggle {
  display: block;
  display: inline-block;
  position: relative;
  width: 56px;
  height: 56px;
  font-size: 24px;
  line-height: 56px;
  text-align: center;
  cursor: pointer;
  color: #fff; }
  .rd-navbar-fixed .rd-navbar-toggle > span {
    position: relative;
    display: block;
    margin: auto;
    transition: .3s all ease;
    transform: rotate(180deg); }
    .rd-navbar-fixed .rd-navbar-toggle > span:before, .rd-navbar-fixed .rd-navbar-toggle > span:after {
      transform-origin: 1.71429px center;
      content: "";
      position: absolute;
      left: 0;
      top: -8px;
      transition: .3s all ease; }
    .rd-navbar-fixed .rd-navbar-toggle > span:after {
      top: 8px; }
    .rd-navbar-fixed .rd-navbar-toggle > span:after, .rd-navbar-fixed .rd-navbar-toggle > span:before, .rd-navbar-fixed .rd-navbar-toggle > span {
      width: 24px;
      height: 4px;
      background-color: #000;
      backface-visibility: hidden;
      border-radius: 0; }
  .rd-navbar-fixed .rd-navbar-toggle.active > span {
    transform: rotate(360deg); }
    .rd-navbar-fixed .rd-navbar-toggle.active > span:before, .rd-navbar-fixed .rd-navbar-toggle.active > span:after {
      top: 0;
      width: 15px; }
    .rd-navbar-fixed .rd-navbar-toggle.active > span:before {
      transform: rotate3d(0, 0, 1, -40deg); }
    .rd-navbar-fixed .rd-navbar-toggle.active > span:after {
      transform: rotate3d(0, 0, 1, 40deg); }
.rd-navbar-fixed .rd-navbar-nav-wrap {
  position: fixed;
  top: -56px;
  left: 0;
  width: 280px;
  padding: 112px 0 56px;
  bottom: -56px;
  color: #292929;
  background: #f5f4f9;
  box-shadow: 0 3px 5px 0 rgba(0, 0, 0, 0.25);
  z-index: 15;
  transform: translateX(-105%); }
  .rd-navbar-fixed .rd-navbar-nav-wrap.active {
    transform: translateX(0); }
.rd-navbar-fixed .rd-navbar-nav {
  display: block;
  height: 100%;
  overflow-y: auto;
  overflow-x: hidden;
  font-size: 16px;
  line-height: 26px;
  text-align: left; }
  .rd-navbar-fixed .rd-navbar-nav:before, .rd-navbar-fixed .rd-navbar-nav:after {
    content: '';
    display: block;
    height: 8px; }
  .rd-navbar-fixed .rd-navbar-nav li > a {
    display: block;
    padding: 11px 56px 11px 16px;
    color: #000; }
  .rd-navbar-fixed .rd-navbar-nav li.opened > a, .rd-navbar-fixed .rd-navbar-nav li.active > a,
  .rd-navbar-fixed .rd-navbar-nav li a:hover {
    color: #000;}
  .rd-navbar-fixed .rd-navbar-nav li.opened > a:hover, .rd-navbar-fixed .rd-navbar-nav li.active > a:hover {
    color: #000;}
  .rd-navbar-fixed .rd-navbar-nav li + li, .rd-navbar-fixed .rd-navbar-nav li .rd-navbar-dropdown, .rd-navbar-fixed .rd-navbar-nav li .rd-navbar-megamenu {
    margin-top: 2px; }
.rd-navbar-fixed .rd-navbar-dropdown,
.rd-navbar-fixed .rd-navbar-megamenu {
  display: none; }
.rd-navbar-fixed .rd-navbar-submenu {
  position: relative; }
  .rd-navbar-fixed .rd-navbar-submenu li > a {
    padding-left: 32px; }
  .rd-navbar-fixed .rd-navbar-submenu.opened > .rd-navbar-dropdown,
  .rd-navbar-fixed .rd-navbar-submenu.opened > .rd-navbar-megamenu {
    display: block; background-color: #fff;}
.rd-navbar-fixed .rd-navbar-submenu-toggle {
  position: absolute;
  z-index: 999;
  top: 0;
  right: 0;
  width: 40px;
  height: 47px;
  line-height: 47px;
  text-align: center;
  color: #fff;
  cursor: pointer;
  line-height: inherit; }
  .rd-navbar-fixed .rd-navbar-submenu-toggle:before {
    content: "";color: #000;
    display: inline-block;
    font-family: "Material Icons";
    font-weight: 400;
    text-rendering: auto;
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
    transform: translate(0, 0); }
  .rd-navbar-fixed .rd-navbar-submenu-toggle:before {
    padding-top: 12px; }
.rd-navbar-fixed .opened > .rd-navbar-submenu-toggle {
  line-height: inherit; }
  .rd-navbar-fixed .opened > .rd-navbar-submenu-toggle:before {
    content: "";
    display: inline-block;
    font-family: "Material Icons";
    font-weight: 400;
    text-rendering: auto;
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
    transform: translate(0, 0); }
.rd-navbar-fixed .rd-navbar-panel-canvas {
  position: fixed;
  height: 56px;
  left: 0;
  top: 0;
  width: 100%;
  background: #fff;
  z-index: 16; }
.rd-navbar-fixed .rd-navbar-panel:after {
  content: '';
  position: fixed;
  z-index: 3;
  top: 0;
  right: 0;
  left: 0;
  height: 56px;
  box-shadow: 0 3px 5px 0 rgba(0, 0, 0, 0.25); }
.rd-navbar-fixed .rd-navbar-toggle {
  position: fixed;
  z-index: 17;
  top: 0;
  left: 0;
  background: transparent; }
  .rd-navbar-fixed .rd-navbar-toggle.active {
    background: #292929; }
.rd-navbar-fixed .rd-navbar-brand {
  display: block;
  text-align: left;
  position: fixed;
  top: 4px;
  left: 56px;
  right: 112px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  font-size: 22px;
  line-height: 46px;
  height: 48px;
  z-index: 17; }
  .rd-navbar-fixed .rd-navbar-brand img {
    display: none; }
  .rd-navbar-fixed .rd-navbar-brand a {
    display: inline-block; }
.rd-navbar-fixed .block-search.rd-navbar-search .block-content.form-group .control .input-text {
  color: #fff;
  background: #3f3f3f;
  border-color: #3f3f3f; }
  .rd-navbar-fixed .block-search.rd-navbar-search .block-content.form-group .control .input-text::-webkit-input-placeholder {
    color: #fff; }
  .rd-navbar-fixed .block-search.rd-navbar-search .block-content.form-group .control .input-text::-moz-placeholder {
    color: #fff; }
  .rd-navbar-fixed .block-search.rd-navbar-search .block-content.form-group .control .input-text:-ms-input-placeholder {
    color: #fff; }
  .rd-navbar-fixed .block-search.rd-navbar-search .block-content.form-group .control .input-text:-moz-placeholder {
    color: #fff; }

.page-main > .page-messages.messages .message {
  padding: 0.8rem 1rem;
  border: 1px solid transparent;
  border-radius: 2px; }
.page-main > .page-messages.messages .message-info,
.page-main > .page-messages.messages .message-notice,
.page-main > .page-messages.messages .message.notice,
.page-main > .page-messages.messages .message.info {
  color: #31708f;
  background-color: #d9edf7;
  border-color: #bce8f1; }
.page-main > .page-messages.messages .message-warning {
  color: #8a6d3b;
  background-color: #fcf8e3;width: 1200px;margin: 0 auto;
  border-color: #faebcc; }
.page-main > .page-messages.messages .message-error {
  color: #a94442;
  background-color: #f2dede;width: 1200px;margin: 0 auto;
  border-color: #ebccd1; }
.page-main > .page-messages.messages .message-success {
  color: #3c763d;
  background-color: #dff0d8;width: 1200px;margin: 0 auto;
  border-color: #d6e9c6; }
  .page-main > .page-messages.messages .message-success > div, .page-main > .page-messages.messages .message-error > div,
  .page-main > .page-messages.messages .message-warning > div{width: 1200px;margin: 0 auto;}

.page-main > .columns .column.main > .message {
  padding: 12px 16px;
  margin-bottom: 0;
  border: none;
  border-radius: 4px; }

.message-info,
.message-notice,
.message.notice,
.message.info {
  color: #0088d2;
  background-color: #e5f3fa;
  border: none; }

.message-warning {
  color: #8a6d3b;
  background-color: #fcf8e3; }

.message-error {
  color: #ff5555;
  background-color: #ffeeee; }

.message-success {
  color: #3bb141;
  background-color: #ebf7ec; }

/**
 * Owl Carousel v2.1.0
 * Copyright 2013-2016 David Deutsch
 * Licensed under MIT (https://github.com/OwlCarousel2/OwlCarousel2/blob/master/LICENSE)
 */
/*
 *  Owl Carousel - Core
 */
.owl-carousel {
  display: none;
  width: 100%;
  -webkit-tap-highlight-color: transparent;
  /* position relative and z-index fix webkit rendering fonts issue */
  position: relative;
  z-index: 1; }

.owl-carousel .owl-stage {
  position: relative;
  -ms-touch-action: pan-Y; }

.owl-carousel .owl-stage:after {
  content: ".";
  display: block;
  clear: both;
  visibility: hidden;
  line-height: 0;
  height: 0; }

.owl-carousel .owl-stage-outer {
  position: relative;
  overflow: hidden;
  /* fix for flashing background */
  -webkit-transform: translate3d(0px, 0px, 0px); }

.owl-carousel .owl-item {
  position: relative;
  min-height: 1px;
  float: left;
  -webkit-backface-visibility: hidden;
  -webkit-tap-highlight-color: transparent;
  -webkit-touch-callout: none; }

.owl-carousel .owl-item img {
  display: block;
  width: 100%;
  -webkit-transform-style: preserve-3d; }

.owl-carousel .owl-nav.disabled,
.owl-carousel .owl-dots.disabled {
  display: none; }

.owl-carousel .owl-nav .owl-prev,
.owl-carousel .owl-nav .owl-next,
.owl-carousel .owl-dot {
  cursor: pointer;
  cursor: hand;
  -webkit-user-select: none;
  -khtml-user-select: none;
  -moz-user-select: none;
  -ms-user-select: none;
  user-select: none; }

.owl-carousel.owl-loaded {
  display: block; }

.owl-carousel.owl-loading {
  opacity: 0;
  display: block; }

.owl-carousel.owl-hidden {
  opacity: 0; }

.owl-carousel.owl-refresh .owl-item {
  display: none; }

.owl-carousel.owl-drag .owl-item {
  -webkit-user-select: none;
  -moz-user-select: none;
  -ms-user-select: none;
  user-select: none; }

.owl-carousel.owl-grab {
  cursor: move;
  cursor: grab; }

.owl-carousel.owl-rtl {
  direction: rtl; }

.owl-carousel.owl-rtl .owl-item {
  float: right; }

/* No Js */
.no-js .owl-carousel {
  display: block; }

/*
 *  Owl Carousel - Animate Plugin
 */
.owl-carousel .animated {
  -webkit-animation-duration: 1000ms;
  animation-duration: 1000ms;
  -webkit-animation-fill-mode: both;
  animation-fill-mode: both; }

.owl-carousel .owl-animated-in {
  z-index: 0; }

.owl-carousel .owl-animated-out {
  z-index: 1; }

.owl-carousel .fadeOut {
  -webkit-animation-name: fadeOut;
  animation-name: fadeOut; }

@-webkit-keyframes fadeOut {
  0% {
    opacity: 1; }
  100% {
    opacity: 0; } }
@keyframes fadeOut {
  0% {
    opacity: 1; }
  100% {
    opacity: 0; } }
/*
 * 	Owl Carousel - Auto Height Plugin
 */
.owl-height {
  transition: height 500ms ease-in-out; }

/*
 * 	Owl Carousel - Lazy Load Plugin
 */
.owl-carousel .owl-item .owl-lazy {
  opacity: 0;
  transition: opacity 400ms ease; }

.owl-carousel .owl-item img.owl-lazy {
  -webkit-transform-style: preserve-3d;
  transform-style: preserve-3d; }

/*
 * 	Owl Carousel - Video Plugin
 */
.owl-carousel .owl-video-wrapper {
  position: relative;
  height: 100%;
  background: #000; }

.owl-carousel .owl-video-play-icon {
  position: absolute;
  height: 80px;
  width: 80px;
  left: 50%;
  top: 50%;
  margin-left: -40px;
  margin-top: -40px;
  background: url("owl.video.play.png") no-repeat;
  cursor: pointer;
  z-index: 1;
  -webkit-backface-visibility: hidden;
  transition: -webkit-transform 100ms ease;
  transition: transform 100ms ease; }

.owl-carousel .owl-video-play-icon:hover {
  -webkit-transform: scale(1.3, 1.3);
  -ms-transform: scale(1.3, 1.3);
  transform: scale(1.3, 1.3); }

.owl-carousel .owl-video-playing .owl-video-tn,
.owl-carousel .owl-video-playing .owl-video-play-icon {
  display: none; }

.owl-carousel .owl-video-tn {
  opacity: 0;
  height: 100%;
  background-position: center center;
  background-repeat: no-repeat;
  background-size: contain;
  transition: opacity 400ms ease; }

.owl-carousel .owl-video-frame {
  position: relative;
  z-index: 1;
  height: 100%;
  width: 100%; }

/*
 *  Core Owl Carousel CSS File
 */
.owl-carousel .owl-nav .owl-prev,
.owl-carousel .owl-nav .owl-next,
.owl-carousel .owl-dot {
  cursor: pointer;
  cursor: hand;
  -webkit-user-select: none;
  -khtml-user-select: none;
  -moz-user-select: none;
  -ms-user-select: none;
  user-select: none; }

.owl-nav {
  position: absolute;
  top: -50px;
  right: 0px; }
  .owl-nav .owl-prev {
    line-height: inherit;
    display: inline-block; }
    .owl-nav .owl-prev:before {
      content: "";
      display: inline-block;
      font-family: "Material Icons";
      font-weight: 400;
      text-rendering: auto;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
      transform: translate(0, 0); }
  .owl-nav .owl-next {
    line-height: inherit;
    display: inline-block; }
    .owl-nav .owl-next:before {
      content: "";
      display: inline-block;
      font-family: "Material Icons";
      font-weight: 400;
      text-rendering: auto;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
      transform: translate(0, 0); }
  .owl-nav .owl-prev,
  .owl-nav .owl-next {
    padding: 0 7px;
    cursor: pointer; }
    .owl-nav .owl-prev:before,
    .owl-nav .owl-next:before {
      font-size: 36px;
      color: #222222;
      transition: 0.3s ease; }
    .owl-nav .owl-prev:hover:before,
    .owl-nav .owl-next:hover:before {
      color: #dd2b35; }

/***/
/* fix */
.owl-carousel .owl-wrapper,
.owl-carousel .owl-item {
  -webkit-backface-visibility: hidden;
  -moz-backface-visibility: hidden;
  -ms-backface-visibility: hidden;
  -webkit-transform: translate3d(0, 0, 0);
  -moz-transform: translate3d(0, 0, 0);
  -ms-transform: translate3d(0, 0, 0); }

[role="tablist"] [role="tab"] {
  position: relative;
  cursor: pointer;
  outline: none;
  margin-bottom: 1rem;
  display: inline-block;
  padding-right: 1rem;
  line-height: inherit; }
  [role="tablist"] [role="tab"]:before {
    /**content: "";**/
    display: inline-block;
    font-family: "Material Icons";
    font-weight: 400;
    text-rendering: auto;
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
    transform: translate(0, 0); }
  [role="tablist"] [role="tab"][aria-expanded="true"] {
    line-height: inherit; }
    [role="tablist"] [role="tab"][aria-expanded="true"]:before {
      /**content: "";**/
      display: inline-block;
      font-family: "Material Icons";
      font-weight: 400;
      text-rendering: auto;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
      transform: translate(0, 0); }
  [role="tablist"] [role="tab"]:before {
    position: absolute;
    right: 0;
    top: 0; }
[role="tablist"] [role="presentation"]:first-child [role="tab"] {
  margin-top: 0; }
[role="tablist"] [role="tabpanel"] {
  margin-bottom: 2rem; }

.block[role="tablist"] .title[role="tab"] {
  display: block; }

/*
*  Mixins
*/
/*
* Buttons
*/
/*
* Price
*/
/*
* Transform Origin
*/
/*
* Transform
*/
/*
* Triangle
*/
/*
* Font Icon
*/
/*
* Clearfix
*/
/*
*  Spinner
*/
/*
* Usefull Functions
*/
/*
* @subsection   RD Navbar Toggles
*/
.rd-navbar-wrap, .rd-navbar-static.rd-navbar--is-clone, .rd-navbar-fixed .rd-navbar-collapse, .rd-navbar-fixed .rd-navbar-collapse:before, .rd-navbar-fixed .rd-navbar-nav-wrap, .rd-navbar-fixed .rd-navbar-submenu, .rd-navbar-fixed .rd-navbar-submenu-toggle {
  transition: 0.3s all cubic-bezier(0.785, 0.135, 0.15, 0.86); }

.rd-navbar, .rd-navbar.rd-navbar--is-clone {
  display: none; }

.rd-navbar-fixed,
.rd-navbar-static,
.rd-navbar-fullwidth,
.rd-navbar-sidebar {
  display: block; }

.select2-container {
  display: inline-block;
  margin: 0;
  position: relative;
  text-align: left;
  vertical-align: middle;
  max-width: 250px; }
  .select2-container.select2-container--open .select2-selection--single {}
    .select2-container.select2-container--open .select2-selection--single .select2-selection__rendered {
      position: relative;
      box-shadow: 2px 2px 5px 0 rgba(0, 0, 0, 0.1);
      z-index: 99; }
  .select2-container .select2-selection--single {
    box-sizing: border-box;
    cursor: pointer;
    display: block;
    height: 40px;
    user-select: none;
    -webkit-user-select: none; }
    .select2-container .select2-selection--single .select2-selection__rendered {
      display: block;
      padding-left: 20px;
      padding-right: 20px;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap; }
    .select2-container .select2-selection--single .select2-selection__clear {
      position: relative; }
  .select2-container[dir="rtl"] .select2-selection--single .select2-selection__rendered {
    padding-right: 8px;
    padding-left: 20px; }
  .select2-container .select2-selection--multiple {
    box-sizing: border-box;
    cursor: pointer;
    display: block;
    min-height: 32px;
    user-select: none;
    -webkit-user-select: none; }
    .select2-container .select2-selection--multiple .select2-selection__rendered {
      display: inline-block;
      overflow: hidden;
      padding-left: 8px;
      text-overflow: ellipsis;
      white-space: nowrap; }
  .select2-container .select2-search--inline {
    float: left; }
    .select2-container .select2-search--inline .select2-search__field {
      box-sizing: border-box;
      border: none;
      font-size: 100%;
      margin-top: 5px;
      padding: 0; }
      .select2-container .select2-search--inline .select2-search__field::-webkit-search-cancel-button {
        -webkit-appearance: none; }

.select2-dropdown {
  border: 1px solid #ebebeb;
  display: block;
  position: absolute;
  left: -100000px;
  width: 100%;
  z-index: 98; }

.select2-results {
  display: block;background: #fff;
  padding: 15px 10px; }

.select2-results__options {
  list-style: none;
  margin: 0;
  padding: 0; }

.select2-results__option {
  padding: 0 0 4px;
  font-size: 12px;
  text-transform: capitalize;
  user-select: none;
  -webkit-user-select: none; }
  .select2-results__option[aria-selected] {
    cursor: pointer; }
  .select2-results__option:last-child {
    padding-bottom: 0; }

.select2-container--open .select2-dropdown {
  left: 0; }

.select2-container--open .select2-dropdown--above {
  border-bottom: none;
  border-bottom-left-radius: 0;
  border-bottom-right-radius: 0; }

.select2-container--open .select2-dropdown--below {
  border-top: none;
  border-top-left-radius: 0;
  border-top-right-radius: 0;
  border-bottom-left-radius: 2px;
  border-bottom-right-radius: 2px;
  box-shadow: 2px 2px 5px 0 rgba(0, 0, 0, 0.1); }

.select2-search--dropdown {
  display: none;
  padding: 4px; }
  .select2-search--dropdown .select2-search__field {
    padding: 4px;
    width: 100%;
    box-sizing: border-box; }
    .select2-search--dropdown .select2-search__field::-webkit-search-cancel-button {
      -webkit-appearance: none; }
  .select2-search--dropdown.select2-search--hide {
    display: none; }

.select2-close-mask {
  border: 0;
  margin: 0;
  padding: 0;
  display: block;
  position: fixed;
  left: 0;
  top: 0;
  min-height: 100%;
  min-width: 100%;
  height: auto;
  width: auto;
  opacity: 0;
  z-index: 99;
  background-color: #fff;
  filter: alpha(opacity=0); }

.select2-hidden-accessible {
  border: 0 !important;
  clip: rect(0 0 0 0) !important;
  height: 1px !important;
  margin: -1px !important;
  overflow: hidden !important;
  padding: 0 !important;
  position: absolute !important;
  width: 1px !important; }

/*
*  Mixins
*/
/*
* Buttons
*/
/*
* Price
*/
/*
* Transform Origin
*/
/*
* Transform
*/
/*
* Triangle
*/
/*
* Font Icon
*/
/*
* Clearfix
*/
/*
*  Spinner
*/
/*
* Usefull Functions
*/
/*
* @subsection   RD Navbar Toggles
*/
.rd-navbar-wrap, .rd-navbar-static.rd-navbar--is-clone, .rd-navbar-fixed .rd-navbar-collapse, .rd-navbar-fixed .rd-navbar-collapse:before, .rd-navbar-fixed .rd-navbar-nav-wrap, .rd-navbar-fixed .rd-navbar-submenu, .rd-navbar-fixed .rd-navbar-submenu-toggle {
  transition: 0.3s all cubic-bezier(0.785, 0.135, 0.15, 0.86); }

.rd-navbar, .rd-navbar.rd-navbar--is-clone {
  display: none; }

.rd-navbar-fixed,
.rd-navbar-static,
.rd-navbar-fullwidth,
.rd-navbar-sidebar {
  display: block; }
  .form-address-edit .field.choice > input[type=checkbox] + .label:before{margin-left: 0;}
.select2-container--default .select2-selection--single {
  border: 1px solid #c5c5c5;border-radius: 10px;
  outline: none;
  font-size: 13px;
  transition: 0.3s ease; }
  .select2-container--default .select2-selection--single:hover {
    background: #f0f0f0; }
  .select2-container--default .select2-selection--single .select2-selection__rendered {
    line-height: 40px; }
  .select2-container--default .select2-selection--single .select2-selection__clear {
    cursor: pointer;
    float: right;
    font-weight: bold; }
  .select2-container--default .select2-selection--single .select2-selection__placeholder {
    color: #999; }
  .select2-container--default .select2-selection--single .select2-selection__arrow {
    height: 26px;
    position: absolute;
    top: -2px;
    right: 5px;
    width: 20px; }
    .select2-container--default .select2-selection--single .select2-selection__arrow b {
      line-height: inherit;
      border: none;
      height: 0;
      position: absolute;
      top: 50%;
      width: 0; }
      .select2-container--default .select2-selection--single .select2-selection__arrow b:before {
        content: "";
        display: inline-block;
        font-family: "Material Icons";
        font-weight: 400;
        text-rendering: auto;
        -webkit-font-smoothing: antialiased;
        -moz-osx-font-smoothing: grayscale;
        transform: translate(0, 0); }
      .select2-container--default .select2-selection--single .select2-selection__arrow b::before {
        font-size: 14px; }
    @media (min-width: 992px) {
      .select2-container--default .select2-selection--single .select2-selection__arrow {
        top: 0; } }
.select2-container--default[dir="rtl"] .select2-selection--single .select2-selection__clear {
  float: left; }
.select2-container--default[dir="rtl"] .select2-selection--single .select2-selection__arrow {
  left: 1px;
  right: auto; }
.select2-container--default.select2-container--disabled .select2-selection--single {
  background-color: #eee;
  cursor: default;
  opacity: 0.3; }
  .select2-container--default.select2-container--disabled .select2-selection--single .select2-selection__clear {
    display: none; }
.select2-container--default.select2-container--open .select2-selection--single .select2-selection__arrow b {
  border-color: transparent transparent #888 transparent;
  border-width: 0 4px 5px 4px; }
.select2-container--default .select2-selection--multiple {
  background-color: white;
  border: 1px solid #f5f5f5;
  border-radius: 4px;
  cursor: text; }
  .select2-container--default .select2-selection--multiple .select2-selection__rendered {
    box-sizing: border-box;
    list-style: none;
    margin: 0;
    padding: 0 5px;
    width: 100%; }
  .select2-container--default .select2-selection--multiple .select2-selection__placeholder {
    color: #999;
    margin-top: 5px;
    float: left; }
  .select2-container--default .select2-selection--multiple .select2-selection__clear {
    cursor: pointer;
    float: right;
    font-weight: bold;
    margin-top: 5px;
    margin-right: 10px; }
  .select2-container--default .select2-selection--multiple .select2-selection__choice {
    background-color: #e4e4e4;
    border: 1px solid #aaa;
    border-radius: 4px;
    cursor: default;
    float: left;
    margin-right: 5px;
    margin-top: 5px;
    padding: 0 5px; }
  .select2-container--default .select2-selection--multiple .select2-selection__choice__remove {
    color: #999;
    cursor: pointer;
    display: inline-block;
    font-weight: bold;
    margin-right: 2px; }
    .select2-container--default .select2-selection--multiple .select2-selection__choice__remove:hover {
      color: #333; }
.select2-container--default[dir="rtl"] .select2-selection--multiple .select2-selection__choice, .select2-container--default[dir="rtl"] .select2-selection--multiple .select2-selection__placeholder, .select2-container--default[dir="rtl"] .select2-selection--multiple .select2-search--inline {
  float: right; }
.select2-container--default[dir="rtl"] .select2-selection--multiple .select2-selection__choice {
  margin-left: 5px;
  margin-right: auto; }
.select2-container--default[dir="rtl"] .select2-selection--multiple .select2-selection__choice__remove {
  margin-left: 2px;
  margin-right: auto; }
.select2-container--default.select2-container--focus .select2-selection--multiple {
  border: solid black 1px;
  outline: 0; }
.select2-container--default.select2-container--disabled .select2-selection--multiple {
  background-color: #eee;
  cursor: default; }
.select2-container--default.select2-container--disabled .select2-selection__choice__remove {
  display: none; }
.select2-container--default.select2-container--open.select2-container--above .select2-selection--single, .select2-container--default.select2-container--open.select2-container--above .select2-selection--multiple {
  border-top-left-radius: 0;
  border-top-right-radius: 0; }
.select2-container--default.select2-container--open.select2-container--below .select2-selection--single, .select2-container--default.select2-container--open.select2-container--below .select2-selection--multiple {
  border-bottom-left-radius: 0;
  border-bottom-right-radius: 0; }
  .select2-container--below{
    width: 60px;
    overflow: hidden;}
    .block dd.item a{display: block; padding: 10px 0;}
    .block dd.item a:hover{color:#00afec;}
.select2-container--default .select2-search--dropdown .select2-search__field {
  border: 1px solid #aaa; }
.select2-container--default .select2-search--inline .select2-search__field {
  background: transparent;
  border: none;
  outline: 0;
  box-shadow: none;
  -webkit-appearance: textfield; }
.select2-container--default .select2-results > .select2-results__options {
  max-height: 300px;
  overflow-y: visible; }
.select2-container--default .select2-results__option[role=group] {
  padding: 0; }
.select2-container--default .select2-results__option[aria-disabled=true] {
  color: #999; }
.select2-container--default .select2-results__option[aria-selected=true] {
  background: none;}
.select2-container--default .select2-results__option .select2-results__option {
  padding-left: 1em; }
  .select2-container--default .select2-results__option .select2-results__option .select2-results__group {
    padding-left: 0; }
  .select2-container--default .select2-results__option .select2-results__option .select2-results__option {
    margin-left: -1em;
    padding-left: 2em; }
    .select2-container--default .select2-results__option .select2-results__option .select2-results__option .select2-results__option {
      margin-left: -2em;
      padding-left: 3em; }
      .select2-container--default .select2-results__option .select2-results__option .select2-results__option .select2-results__option .select2-results__option {
        margin-left: -3em;
        padding-left: 4em; }
        .select2-container--default .select2-results__option .select2-results__option .select2-results__option .select2-results__option .select2-results__option .select2-results__option {
          margin-left: -4em;
          padding-left: 5em; }
          .select2-container--default .select2-results__option .select2-results__option .select2-results__option .select2-results__option .select2-results__option .select2-results__option .select2-results__option {
            margin-left: -5em;
            padding-left: 6em; }
.select2-container--default .select2-results__option--highlighted[aria-selected] {
  background: none;
  color: #8aa4c1; }
.select2-container--default .select2-results__group {
  cursor: default;
  display: block;
  padding: 6px; }

.product.info #product-review-container .select2-container--default .select2-selection--single .select2-selection__rendered {
  /**padding-right: 25px;**/ }
.product.info #product-review-container .select2-container--default .select2-selection--single .select2-selection__arrow {
  right: 0; }

/**
* @subsection   Animate.css
*
* @description  A bunch of cool, fun, and cross-browser animations
*               for you to use.
*
* @author       Daniel Eden
* @link         http://daneden.me/animate
* @license      MIT license - http://opensource.org/licenses/MIT
*/
.animated {
  -webkit-animation-duration: 1s;
  animation-duration: 1s;
  -webkit-animation-fill-mode: both;
  animation-fill-mode: both;
  opacity: 1; }

.animated.infinite {
  -webkit-animation-iteration-count: infinite;
  animation-iteration-count: infinite; }

.animated.hinge {
  -webkit-animation-duration: 2s;
  animation-duration: 2s; }

.not-animated {
  opacity: 0; }

/**
* Bounce Keyframes Animation
*/
@-webkit-keyframes bounce {
  0%, 20%, 53%, 80%, 100% {
    -webkit-transition-timing-function: cubic-bezier(0.215, 0.61, 0.355, 1);
    transition-timing-function: cubic-bezier(0.215, 0.61, 0.355, 1);
    -webkit-transform: translate3d(0, 0, 0);
    transform: translate3d(0, 0, 0); }
  40%, 43% {
    -webkit-transition-timing-function: cubic-bezier(0.755, 0.05, 0.855, 0.06);
    transition-timing-function: cubic-bezier(0.755, 0.05, 0.855, 0.06);
    -webkit-transform: translate3d(0, -30px, 0);
    transform: translate3d(0, -30px, 0); }
  70% {
    -webkit-transition-timing-function: cubic-bezier(0.755, 0.05, 0.855, 0.06);
    transition-timing-function: cubic-bezier(0.755, 0.05, 0.855, 0.06);
    -webkit-transform: translate3d(0, -15px, 0);
    transform: translate3d(0, -15px, 0); }
  90% {
    -webkit-transform: translate3d(0, -4px, 0);
    transform: translate3d(0, -4px, 0); } }
.bounce {
  -webkit-animation-name: bounce;
  animation-name: bounce;
  -webkit-transform-origin: center bottom;
  transform-origin: center bottom; }

/**
* Flash Keyframes Animation
*/
@-webkit-keyframes flash {
  0%, 50%, 100% {
    opacity: 1; }
  25%, 75% {
    opacity: 0; } }
@keyframes flash {
  0%, 50%, 100% {
    opacity: 1; }
  25%, 75% {
    opacity: 0; } }
.flash {
  -webkit-animation-name: flash;
  animation-name: flash; }

/**
* Pulse Keyframes Animation
*
* @author Nick Pettit
* @link https://github.com/nickpettit/glide
*/
@-webkit-keyframes pulse {
  0% {
    -webkit-transform: scale3d(1, 1, 1);
    transform: scale3d(1, 1, 1); }
  50% {
    -webkit-transform: scale3d(1.05, 1.05, 1.05);
    transform: scale3d(1.05, 1.05, 1.05); }
  100% {
    -webkit-transform: scale3d(1, 1, 1);
    transform: scale3d(1, 1, 1); } }
@keyframes pulse {
  0% {
    -webkit-transform: scale3d(1, 1, 1);
    transform: scale3d(1, 1, 1); }
  50% {
    -webkit-transform: scale3d(1.05, 1.05, 1.05);
    transform: scale3d(1.05, 1.05, 1.05); }
  100% {
    -webkit-transform: scale3d(1, 1, 1);
    transform: scale3d(1, 1, 1); } }
.pulse {
  -webkit-animation-name: pulse;
  animation-name: pulse; }

/**
* RubberBand Keyframes Animation
*/
@-webkit-keyframes rubberBand {
  0% {
    -webkit-transform: scale3d(1, 1, 1);
    transform: scale3d(1, 1, 1); }
  30% {
    -webkit-transform: scale3d(1.25, 0.75, 1);
    transform: scale3d(1.25, 0.75, 1); }
  40% {
    -webkit-transform: scale3d(0.75, 1.25, 1);
    transform: scale3d(0.75, 1.25, 1); }
  50% {
    -webkit-transform: scale3d(1.15, 0.85, 1);
    transform: scale3d(1.15, 0.85, 1); }
  65% {
    -webkit-transform: scale3d(0.95, 1.05, 1);
    transform: scale3d(0.95, 1.05, 1); }
  75% {
    -webkit-transform: scale3d(1.05, 0.95, 1);
    transform: scale3d(1.05, 0.95, 1); }
  100% {
    -webkit-transform: scale3d(1, 1, 1);
    transform: scale3d(1, 1, 1); } }
@keyframes rubberBand {
  0% {
    -webkit-transform: scale3d(1, 1, 1);
    transform: scale3d(1, 1, 1); }
  30% {
    -webkit-transform: scale3d(1.25, 0.75, 1);
    transform: scale3d(1.25, 0.75, 1); }
  40% {
    -webkit-transform: scale3d(0.75, 1.25, 1);
    transform: scale3d(0.75, 1.25, 1); }
  50% {
    -webkit-transform: scale3d(1.15, 0.85, 1);
    transform: scale3d(1.15, 0.85, 1); }
  65% {
    -webkit-transform: scale3d(0.95, 1.05, 1);
    transform: scale3d(0.95, 1.05, 1); }
  75% {
    -webkit-transform: scale3d(1.05, 0.95, 1);
    transform: scale3d(1.05, 0.95, 1); }
  100% {
    -webkit-transform: scale3d(1, 1, 1);
    transform: scale3d(1, 1, 1); } }
.rubberBand {
  -webkit-animation-name: rubberBand;
  animation-name: rubberBand; }

/**
* Shake Keyframes Animation
*/
@-webkit-keyframes shake {
  0%, 100% {
    -webkit-transform: translate3d(0, 0, 0);
    transform: translate3d(0, 0, 0); }
  10%, 30%, 50%, 70%, 90% {
    -webkit-transform: translate3d(-10px, 0, 0);
    transform: translate3d(-10px, 0, 0); }
  20%, 40%, 60%, 80% {
    -webkit-transform: translate3d(10px, 0, 0);
    transform: translate3d(10px, 0, 0); } }
@keyframes shake {
  0%, 100% {
    -webkit-transform: translate3d(0, 0, 0);
    transform: translate3d(0, 0, 0); }
  10%, 30%, 50%, 70%, 90% {
    -webkit-transform: translate3d(-10px, 0, 0);
    transform: translate3d(-10px, 0, 0); }
  20%, 40%, 60%, 80% {
    -webkit-transform: translate3d(10px, 0, 0);
    transform: translate3d(10px, 0, 0); } }
.shake {
  -webkit-animation-name: shake;
  animation-name: shake; }

/**
* Swing Keyframes Animation
*/
@-webkit-keyframes swing {
  20% {
    -webkit-transform: rotate3d(0, 0, 1, 15deg);
    transform: rotate3d(0, 0, 1, 15deg); }
  40% {
    -webkit-transform: rotate3d(0, 0, 1, -10deg);
    transform: rotate3d(0, 0, 1, -10deg); }
  60% {
    -webkit-transform: rotate3d(0, 0, 1, 5deg);
    transform: rotate3d(0, 0, 1, 5deg); }
  80% {
    -webkit-transform: rotate3d(0, 0, 1, -5deg);
    transform: rotate3d(0, 0, 1, -5deg); }
  100% {
    -webkit-transform: rotate3d(0, 0, 1, 0deg);
    transform: rotate3d(0, 0, 1, 0deg); } }
@keyframes swing {
  20% {
    -webkit-transform: rotate3d(0, 0, 1, 15deg);
    transform: rotate3d(0, 0, 1, 15deg); }
  40% {
    -webkit-transform: rotate3d(0, 0, 1, -10deg);
    transform: rotate3d(0, 0, 1, -10deg); }
  60% {
    -webkit-transform: rotate3d(0, 0, 1, 5deg);
    transform: rotate3d(0, 0, 1, 5deg); }
  80% {
    -webkit-transform: rotate3d(0, 0, 1, -5deg);
    transform: rotate3d(0, 0, 1, -5deg); }
  100% {
    -webkit-transform: rotate3d(0, 0, 1, 0deg);
    transform: rotate3d(0, 0, 1, 0deg); } }
.swing {
  -webkit-transform-origin: top center;
  transform-origin: top center;
  -webkit-animation-name: swing;
  animation-name: swing; }

/**
* Tada Keyframes Animation
*/
@-webkit-keyframes tada {
  0% {
    -webkit-transform: scale3d(1, 1, 1);
    transform: scale3d(1, 1, 1); }
  10%, 20% {
    -webkit-transform: scale3d(0.9, 0.9, 0.9) rotate3d(0, 0, 1, -3deg);
    transform: scale3d(0.9, 0.9, 0.9) rotate3d(0, 0, 1, -3deg); }
  30%, 50%, 70%, 90% {
    -webkit-transform: scale3d(1.1, 1.1, 1.1) rotate3d(0, 0, 1, 3deg);
    transform: scale3d(1.1, 1.1, 1.1) rotate3d(0, 0, 1, 3deg); }
  40%, 60%, 80% {
    -webkit-transform: scale3d(1.1, 1.1, 1.1) rotate3d(0, 0, 1, -3deg);
    transform: scale3d(1.1, 1.1, 1.1) rotate3d(0, 0, 1, -3deg); }
  100% {
    -webkit-transform: scale3d(1, 1, 1);
    transform: scale3d(1, 1, 1); } }
@keyframes tada {
  0% {
    -webkit-transform: scale3d(1, 1, 1);
    transform: scale3d(1, 1, 1); }
  10%, 20% {
    -webkit-transform: scale3d(0.9, 0.9, 0.9) rotate3d(0, 0, 1, -3deg);
    transform: scale3d(0.9, 0.9, 0.9) rotate3d(0, 0, 1, -3deg); }
  30%, 50%, 70%, 90% {
    -webkit-transform: scale3d(1.1, 1.1, 1.1) rotate3d(0, 0, 1, 3deg);
    transform: scale3d(1.1, 1.1, 1.1) rotate3d(0, 0, 1, 3deg); }
  40%, 60%, 80% {
    -webkit-transform: scale3d(1.1, 1.1, 1.1) rotate3d(0, 0, 1, -3deg);
    transform: scale3d(1.1, 1.1, 1.1) rotate3d(0, 0, 1, -3deg); }
  100% {
    -webkit-transform: scale3d(1, 1, 1);
    transform: scale3d(1, 1, 1); } }
.tada {
  -webkit-animation-name: tada;
  animation-name: tada; }

/**
* Wobble Keyframes Animation
*
* @author Nick Pettit
* @link https://github.com/nickpettit/glide
*/
@-webkit-keyframes wobble {
  0% {
    -webkit-transform: none;
    transform: none; }
  15% {
    -webkit-transform: translate3d(-25%, 0, 0) rotate3d(0, 0, 1, -5deg);
    transform: translate3d(-25%, 0, 0) rotate3d(0, 0, 1, -5deg); }
  30% {
    -webkit-transform: translate3d(20%, 0, 0) rotate3d(0, 0, 1, 3deg);
    transform: translate3d(20%, 0, 0) rotate3d(0, 0, 1, 3deg); }
  45% {
    -webkit-transform: translate3d(-15%, 0, 0) rotate3d(0, 0, 1, -3deg);
    transform: translate3d(-15%, 0, 0) rotate3d(0, 0, 1, -3deg); }
  60% {
    -webkit-transform: translate3d(10%, 0, 0) rotate3d(0, 0, 1, 2deg);
    transform: translate3d(10%, 0, 0) rotate3d(0, 0, 1, 2deg); }
  75% {
    -webkit-transform: translate3d(-5%, 0, 0) rotate3d(0, 0, 1, -1deg);
    transform: translate3d(-5%, 0, 0) rotate3d(0, 0, 1, -1deg); }
  100% {
    -webkit-transform: none;
    transform: none; } }
@keyframes wobble {
  0% {
    -webkit-transform: none;
    transform: none; }
  15% {
    -webkit-transform: translate3d(-25%, 0, 0) rotate3d(0, 0, 1, -5deg);
    transform: translate3d(-25%, 0, 0) rotate3d(0, 0, 1, -5deg); }
  30% {
    -webkit-transform: translate3d(20%, 0, 0) rotate3d(0, 0, 1, 3deg);
    transform: translate3d(20%, 0, 0) rotate3d(0, 0, 1, 3deg); }
  45% {
    -webkit-transform: translate3d(-15%, 0, 0) rotate3d(0, 0, 1, -3deg);
    transform: translate3d(-15%, 0, 0) rotate3d(0, 0, 1, -3deg); }
  60% {
    -webkit-transform: translate3d(10%, 0, 0) rotate3d(0, 0, 1, 2deg);
    transform: translate3d(10%, 0, 0) rotate3d(0, 0, 1, 2deg); }
  75% {
    -webkit-transform: translate3d(-5%, 0, 0) rotate3d(0, 0, 1, -1deg);
    transform: translate3d(-5%, 0, 0) rotate3d(0, 0, 1, -1deg); }
  100% {
    -webkit-transform: none;
    transform: none; } }
.wobble {
  -webkit-animation-name: wobble;
  animation-name: wobble; }

/**
* BounceIn Keyframes Animation
*/
@-webkit-keyframes bounceIn {
  0%, 20%, 40%, 60%, 80%, 100% {
    -webkit-transition-timing-function: cubic-bezier(0.215, 0.61, 0.355, 1);
    transition-timing-function: cubic-bezier(0.215, 0.61, 0.355, 1); }
  0% {
    opacity: 0;
    -webkit-transform: scale3d(0.3, 0.3, 0.3);
    transform: scale3d(0.3, 0.3, 0.3); }
  20% {
    -webkit-transform: scale3d(1.1, 1.1, 1.1);
    transform: scale3d(1.1, 1.1, 1.1); }
  40% {
    -webkit-transform: scale3d(0.9, 0.9, 0.9);
    transform: scale3d(0.9, 0.9, 0.9); }
  60% {
    opacity: 1;
    -webkit-transform: scale3d(1.03, 1.03, 1.03);
    transform: scale3d(1.03, 1.03, 1.03); }
  80% {
    -webkit-transform: scale3d(0.97, 0.97, 0.97);
    transform: scale3d(0.97, 0.97, 0.97); }
  100% {
    opacity: 1;
    -webkit-transform: scale3d(1, 1, 1);
    transform: scale3d(1, 1, 1); } }
@keyframes bounceIn {
  0%, 20%, 40%, 60%, 80%, 100% {
    -webkit-transition-timing-function: cubic-bezier(0.215, 0.61, 0.355, 1);
    transition-timing-function: cubic-bezier(0.215, 0.61, 0.355, 1); }
  0% {
    opacity: 0;
    -webkit-transform: scale3d(0.3, 0.3, 0.3);
    transform: scale3d(0.3, 0.3, 0.3); }
  20% {
    -webkit-transform: scale3d(1.1, 1.1, 1.1);
    transform: scale3d(1.1, 1.1, 1.1); }
  40% {
    -webkit-transform: scale3d(0.9, 0.9, 0.9);
    transform: scale3d(0.9, 0.9, 0.9); }
  60% {
    opacity: 1;
    -webkit-transform: scale3d(1.03, 1.03, 1.03);
    transform: scale3d(1.03, 1.03, 1.03); }
  80% {
    -webkit-transform: scale3d(0.97, 0.97, 0.97);
    transform: scale3d(0.97, 0.97, 0.97); }
  100% {
    opacity: 1;
    -webkit-transform: scale3d(1, 1, 1);
    transform: scale3d(1, 1, 1); } }
.bounceIn {
  -webkit-animation-name: bounceIn;
  animation-name: bounceIn;
  -webkit-animation-duration: .75s;
  animation-duration: .75s; }

/**
* BounceInDown Keyframes Animation
*/
@-webkit-keyframes bounceInDown {
  0%, 60%, 75%, 90%, 100% {
    -webkit-transition-timing-function: cubic-bezier(0.215, 0.61, 0.355, 1);
    transition-timing-function: cubic-bezier(0.215, 0.61, 0.355, 1); }
  0% {
    opacity: 0;
    -webkit-transform: translate3d(0, -3000px, 0);
    transform: translate3d(0, -3000px, 0); }
  60% {
    opacity: 1;
    -webkit-transform: translate3d(0, 25px, 0);
    transform: translate3d(0, 25px, 0); }
  75% {
    -webkit-transform: translate3d(0, -10px, 0);
    transform: translate3d(0, -10px, 0); }
  90% {
    -webkit-transform: translate3d(0, 5px, 0);
    transform: translate3d(0, 5px, 0); }
  100% {
    -webkit-transform: none;
    transform: none; } }
@keyframes bounceInDown {
  0%, 60%, 75%, 90%, 100% {
    -webkit-transition-timing-function: cubic-bezier(0.215, 0.61, 0.355, 1);
    transition-timing-function: cubic-bezier(0.215, 0.61, 0.355, 1); }
  0% {
    opacity: 0;
    -webkit-transform: translate3d(0, -3000px, 0);
    transform: translate3d(0, -3000px, 0); }
  60% {
    opacity: 1;
    -webkit-transform: translate3d(0, 25px, 0);
    transform: translate3d(0, 25px, 0); }
  75% {
    -webkit-transform: translate3d(0, -10px, 0);
    transform: translate3d(0, -10px, 0); }
  90% {
    -webkit-transform: translate3d(0, 5px, 0);
    transform: translate3d(0, 5px, 0); }
  100% {
    -webkit-transform: none;
    transform: none; } }
.bounceInDown {
  -webkit-animation-name: bounceInDown;
  animation-name: bounceInDown; }

/**
* BounceInLeft Keyframes Animation
*/
@-webkit-keyframes bounceInLeft {
  0%, 60%, 75%, 90%, 100% {
    -webkit-transition-timing-function: cubic-bezier(0.215, 0.61, 0.355, 1);
    transition-timing-function: cubic-bezier(0.215, 0.61, 0.355, 1); }
  0% {
    opacity: 0;
    -webkit-transform: translate3d(-3000px, 0, 0);
    transform: translate3d(-3000px, 0, 0); }
  60% {
    opacity: 1;
    -webkit-transform: translate3d(25px, 0, 0);
    transform: translate3d(25px, 0, 0); }
  75% {
    -webkit-transform: translate3d(-10px, 0, 0);
    transform: translate3d(-10px, 0, 0); }
  90% {
    -webkit-transform: translate3d(5px, 0, 0);
    transform: translate3d(5px, 0, 0); }
  100% {
    -webkit-transform: none;
    transform: none; } }
@keyframes bounceInLeft {
  0%, 60%, 75%, 90%, 100% {
    -webkit-transition-timing-function: cubic-bezier(0.215, 0.61, 0.355, 1);
    transition-timing-function: cubic-bezier(0.215, 0.61, 0.355, 1); }
  0% {
    opacity: 0;
    -webkit-transform: translate3d(-3000px, 0, 0);
    transform: translate3d(-3000px, 0, 0); }
  60% {
    opacity: 1;
    -webkit-transform: translate3d(25px, 0, 0);
    transform: translate3d(25px, 0, 0); }
  75% {
    -webkit-transform: translate3d(-10px, 0, 0);
    transform: translate3d(-10px, 0, 0); }
  90% {
    -webkit-transform: translate3d(5px, 0, 0);
    transform: translate3d(5px, 0, 0); }
  100% {
    -webkit-transform: none;
    transform: none; } }
.bounceInLeft {
  -webkit-animation-name: bounceInLeft;
  animation-name: bounceInLeft; }

/**
* BounceInRight Keyframes Animation
*/
@-webkit-keyframes bounceInRight {
  0%, 60%, 75%, 90%, 100% {
    -webkit-transition-timing-function: cubic-bezier(0.215, 0.61, 0.355, 1);
    transition-timing-function: cubic-bezier(0.215, 0.61, 0.355, 1); }
  0% {
    opacity: 0;
    -webkit-transform: translate3d(3000px, 0, 0);
    transform: translate3d(3000px, 0, 0); }
  60% {
    opacity: 1;
    -webkit-transform: translate3d(-25px, 0, 0);
    transform: translate3d(-25px, 0, 0); }
  75% {
    -webkit-transform: translate3d(10px, 0, 0);
    transform: translate3d(10px, 0, 0); }
  90% {
    -webkit-transform: translate3d(-5px, 0, 0);
    transform: translate3d(-5px, 0, 0); }
  100% {
    -webkit-transform: none;
    transform: none; } }
@keyframes bounceInRight {
  0%, 60%, 75%, 90%, 100% {
    -webkit-transition-timing-function: cubic-bezier(0.215, 0.61, 0.355, 1);
    transition-timing-function: cubic-bezier(0.215, 0.61, 0.355, 1); }
  0% {
    opacity: 0;
    -webkit-transform: translate3d(3000px, 0, 0);
    transform: translate3d(3000px, 0, 0); }
  60% {
    opacity: 1;
    -webkit-transform: translate3d(-25px, 0, 0);
    transform: translate3d(-25px, 0, 0); }
  75% {
    -webkit-transform: translate3d(10px, 0, 0);
    transform: translate3d(10px, 0, 0); }
  90% {
    -webkit-transform: translate3d(-5px, 0, 0);
    transform: translate3d(-5px, 0, 0); }
  100% {
    -webkit-transform: none;
    transform: none; } }
.bounceInRight {
  -webkit-animation-name: bounceInRight;
  animation-name: bounceInRight; }

/**
* BounceInUp Keyframes Animation
*/
@-webkit-keyframes bounceInUp {
  0%, 60%, 75%, 90%, 100% {
    -webkit-transition-timing-function: cubic-bezier(0.215, 0.61, 0.355, 1);
    transition-timing-function: cubic-bezier(0.215, 0.61, 0.355, 1); }
  0% {
    opacity: 0;
    -webkit-transform: translate3d(0, 3000px, 0);
    transform: translate3d(0, 3000px, 0); }
  60% {
    opacity: 1;
    -webkit-transform: translate3d(0, -20px, 0);
    transform: translate3d(0, -20px, 0); }
  75% {
    -webkit-transform: translate3d(0, 10px, 0);
    transform: translate3d(0, 10px, 0); }
  90% {
    -webkit-transform: translate3d(0, -5px, 0);
    transform: translate3d(0, -5px, 0); }
  100% {
    -webkit-transform: translate3d(0, 0, 0);
    transform: translate3d(0, 0, 0); } }
@keyframes bounceInUp {
  0%, 60%, 75%, 90%, 100% {
    -webkit-transition-timing-function: cubic-bezier(0.215, 0.61, 0.355, 1);
    transition-timing-function: cubic-bezier(0.215, 0.61, 0.355, 1); }
  0% {
    opacity: 0;
    -webkit-transform: translate3d(0, 3000px, 0);
    transform: translate3d(0, 3000px, 0); }
  60% {
    opacity: 1;
    -webkit-transform: translate3d(0, -20px, 0);
    transform: translate3d(0, -20px, 0); }
  75% {
    -webkit-transform: translate3d(0, 10px, 0);
    transform: translate3d(0, 10px, 0); }
  90% {
    -webkit-transform: translate3d(0, -5px, 0);
    transform: translate3d(0, -5px, 0); }
  100% {
    -webkit-transform: translate3d(0, 0, 0);
    transform: translate3d(0, 0, 0); } }
.bounceInUp {
  -webkit-animation-name: bounceInUp;
  animation-name: bounceInUp; }

/**
* BounceOut Keyframes Animation
*/
@-webkit-keyframes bounceOut {
  20% {
    -webkit-transform: scale3d(0.9, 0.9, 0.9);
    transform: scale3d(0.9, 0.9, 0.9); }
  50%, 55% {
    opacity: 1;
    -webkit-transform: scale3d(1.1, 1.1, 1.1);
    transform: scale3d(1.1, 1.1, 1.1); }
  100% {
    opacity: 0;
    -webkit-transform: scale3d(0.3, 0.3, 0.3);
    transform: scale3d(0.3, 0.3, 0.3); } }
@keyframes bounceOut {
  20% {
    -webkit-transform: scale3d(0.9, 0.9, 0.9);
    transform: scale3d(0.9, 0.9, 0.9); }
  50%, 55% {
    opacity: 1;
    -webkit-transform: scale3d(1.1, 1.1, 1.1);
    transform: scale3d(1.1, 1.1, 1.1); }
  100% {
    opacity: 0;
    -webkit-transform: scale3d(0.3, 0.3, 0.3);
    transform: scale3d(0.3, 0.3, 0.3); } }
.bounceOut {
  -webkit-animation-name: bounceOut;
  animation-name: bounceOut;
  -webkit-animation-duration: .75s;
  animation-duration: .75s; }

/**
* BounceOutDown Keyframes Animation
*/
@-webkit-keyframes bounceOutDown {
  20% {
    -webkit-transform: translate3d(0, 10px, 0);
    transform: translate3d(0, 10px, 0); }
  40%, 45% {
    opacity: 1;
    -webkit-transform: translate3d(0, -20px, 0);
    transform: translate3d(0, -20px, 0); }
  100% {
    opacity: 0;
    -webkit-transform: translate3d(0, 2000px, 0);
    transform: translate3d(0, 2000px, 0); } }
@keyframes bounceOutDown {
  20% {
    -webkit-transform: translate3d(0, 10px, 0);
    transform: translate3d(0, 10px, 0); }
  40%, 45% {
    opacity: 1;
    -webkit-transform: translate3d(0, -20px, 0);
    transform: translate3d(0, -20px, 0); }
  100% {
    opacity: 0;
    -webkit-transform: translate3d(0, 2000px, 0);
    transform: translate3d(0, 2000px, 0); } }
.bounceOutDown {
  -webkit-animation-name: bounceOutDown;
  animation-name: bounceOutDown; }

/**
* BounceOutLeft Keyframes Animation
*/
@-webkit-keyframes bounceOutLeft {
  20% {
    opacity: 1;
    -webkit-transform: translate3d(20px, 0, 0);
    transform: translate3d(20px, 0, 0); }
  100% {
    opacity: 0;
    -webkit-transform: translate3d(-2000px, 0, 0);
    transform: translate3d(-2000px, 0, 0); } }
@keyframes bounceOutLeft {
  20% {
    opacity: 1;
    -webkit-transform: translate3d(20px, 0, 0);
    transform: translate3d(20px, 0, 0); }
  100% {
    opacity: 0;
    -webkit-transform: translate3d(-2000px, 0, 0);
    transform: translate3d(-2000px, 0, 0); } }
.bounceOutLeft {
  -webkit-animation-name: bounceOutLeft;
  animation-name: bounceOutLeft; }

/**
* BounceOutRight Keyframes Animation
*/
@-webkit-keyframes bounceOutRight {
  20% {
    opacity: 1;
    -webkit-transform: translate3d(-20px, 0, 0);
    transform: translate3d(-20px, 0, 0); }
  100% {
    opacity: 0;
    -webkit-transform: translate3d(2000px, 0, 0);
    transform: translate3d(2000px, 0, 0); } }
@keyframes bounceOutRight {
  20% {
    opacity: 1;
    -webkit-transform: translate3d(-20px, 0, 0);
    transform: translate3d(-20px, 0, 0); }
  100% {
    opacity: 0;
    -webkit-transform: translate3d(2000px, 0, 0);
    transform: translate3d(2000px, 0, 0); } }
.bounceOutRight {
  -webkit-animation-name: bounceOutRight;
  animation-name: bounceOutRight; }

/**
* BounceOutUp Keyframes Animation
*/
@-webkit-keyframes bounceOutUp {
  20% {
    -webkit-transform: translate3d(0, -10px, 0);
    transform: translate3d(0, -10px, 0); }
  40%, 45% {
    opacity: 1;
    -webkit-transform: translate3d(0, 20px, 0);
    transform: translate3d(0, 20px, 0); }
  100% {
    opacity: 0;
    -webkit-transform: translate3d(0, -2000px, 0);
    transform: translate3d(0, -2000px, 0); } }
@keyframes bounceOutUp {
  20% {
    -webkit-transform: translate3d(0, -10px, 0);
    transform: translate3d(0, -10px, 0); }
  40%, 45% {
    opacity: 1;
    -webkit-transform: translate3d(0, 20px, 0);
    transform: translate3d(0, 20px, 0); }
  100% {
    opacity: 0;
    -webkit-transform: translate3d(0, -2000px, 0);
    transform: translate3d(0, -2000px, 0); } }
.bounceOutUp {
  -webkit-animation-name: bounceOutUp;
  animation-name: bounceOutUp; }

/**
* FadeIn Keyframes Animation
*/
@-webkit-keyframes fadeIn {
  0% {
    opacity: 0; }
  100% {
    opacity: 1; } }
@keyframes fadeIn {
  0% {
    opacity: 0; }
  100% {
    opacity: 1; } }
.fadeIn {
  -webkit-animation-name: fadeIn;
  animation-name: fadeIn; }

/**
* FadeInDown Keyframes Animation
*/
@-webkit-keyframes fadeInDown {
  0% {
    opacity: 0;
    -webkit-transform: translate3d(0, -100%, 0);
    transform: translate3d(0, -100%, 0); }
  100% {
    opacity: 1;
    -webkit-transform: none;
    transform: none; } }
@keyframes fadeInDown {
  0% {
    opacity: 0;
    -webkit-transform: translate3d(0, -100%, 0);
    transform: translate3d(0, -100%, 0); }
  100% {
    opacity: 1;
    -webkit-transform: none;
    transform: none; } }
.fadeInDown {
  -webkit-animation-name: fadeInDown;
  animation-name: fadeInDown; }

/**
* FadeInDownBig Keyframes Animation
*/
@-webkit-keyframes fadeInDownBig {
  0% {
    opacity: 0;
    -webkit-transform: translate3d(0, -2000px, 0);
    transform: translate3d(0, -2000px, 0); }
  100% {
    opacity: 1;
    -webkit-transform: none;
    transform: none; } }
@keyframes fadeInDownBig {
  0% {
    opacity: 0;
    -webkit-transform: translate3d(0, -2000px, 0);
    transform: translate3d(0, -2000px, 0); }
  100% {
    opacity: 1;
    -webkit-transform: none;
    transform: none; } }
.fadeInDownBig {
  -webkit-animation-name: fadeInDownBig;
  animation-name: fadeInDownBig; }

/**
* FadeInLeft Keyframes Animation
*/
@-webkit-keyframes fadeInLeft {
  0% {
    opacity: 0;
    -webkit-transform: translate3d(-100%, 0, 0);
    transform: translate3d(-100%, 0, 0); }
  100% {
    opacity: 1;
    -webkit-transform: none;
    transform: none; } }
@keyframes fadeInLeft {
  0% {
    opacity: 0;
    -webkit-transform: translate3d(-100%, 0, 0);
    transform: translate3d(-100%, 0, 0); }
  100% {
    opacity: 1;
    -webkit-transform: none;
    transform: none; } }
.fadeInLeft {
  -webkit-animation-name: fadeInLeft;
  animation-name: fadeInLeft; }

/**
* FadeInLeftBig Keyframes Animation
*/
@-webkit-keyframes fadeInLeftBig {
  0% {
    opacity: 0;
    -webkit-transform: translate3d(-2000px, 0, 0);
    transform: translate3d(-2000px, 0, 0); }
  100% {
    opacity: 1;
    -webkit-transform: none;
    transform: none; } }
@keyframes fadeInLeftBig {
  0% {
    opacity: 0;
    -webkit-transform: translate3d(-2000px, 0, 0);
    transform: translate3d(-2000px, 0, 0); }
  100% {
    opacity: 1;
    -webkit-transform: none;
    transform: none; } }
.fadeInLeftBig {
  -webkit-animation-name: fadeInLeftBig;
  animation-name: fadeInLeftBig; }

/**
* FadeInRight Keyframes Animation
*/
@-webkit-keyframes fadeInRight {
  0% {
    opacity: 0;
    -webkit-transform: translate3d(100%, 0, 0);
    transform: translate3d(100%, 0, 0); }
  100% {
    opacity: 1;
    -webkit-transform: none;
    transform: none; } }
@keyframes fadeInRight {
  0% {
    opacity: 0;
    -webkit-transform: translate3d(100%, 0, 0);
    transform: translate3d(100%, 0, 0); }
  100% {
    opacity: 1;
    -webkit-transform: none;
    transform: none; } }
.fadeInRight {
  -webkit-animation-name: fadeInRight;
  animation-name: fadeInRight; }

/**
* FadeInRightBig Keyframes Animation
*/
@-webkit-keyframes fadeInRightBig {
  0% {
    opacity: 0;
    -webkit-transform: translate3d(2000px, 0, 0);
    transform: translate3d(2000px, 0, 0); }
  100% {
    opacity: 1;
    -webkit-transform: none;
    transform: none; } }
@keyframes fadeInRightBig {
  0% {
    opacity: 0;
    -webkit-transform: translate3d(2000px, 0, 0);
    transform: translate3d(2000px, 0, 0); }
  100% {
    opacity: 1;
    -webkit-transform: none;
    transform: none; } }
.fadeInRightBig {
  -webkit-animation-name: fadeInRightBig;
  animation-name: fadeInRightBig; }

/**
* FadeInUp Keyframes Animation
*/
@-webkit-keyframes fadeInUp {
  0% {
    opacity: 0;
    -webkit-transform: translate3d(0, 100%, 0);
    transform: translate3d(0, 100%, 0); }
  100% {
    opacity: 1;
    -webkit-transform: none;
    transform: none; } }
@keyframes fadeInUp {
  0% {
    opacity: 0;
    -webkit-transform: translate3d(0, 100%, 0);
    transform: translate3d(0, 100%, 0); }
  100% {
    opacity: 1;
    -webkit-transform: none;
    transform: none; } }
.fadeInUp {
  -webkit-animation-name: fadeInUp;
  animation-name: fadeInUp; }

/**
* FadeInUpBig Keyframes Animation
*/
@-webkit-keyframes fadeInUpBig {
  0% {
    opacity: 0;
    -webkit-transform: translate3d(0, 2000px, 0);
    transform: translate3d(0, 2000px, 0); }
  100% {
    opacity: 1;
    -webkit-transform: none;
    transform: none; } }
@keyframes fadeInUpBig {
  0% {
    opacity: 0;
    -webkit-transform: translate3d(0, 2000px, 0);
    transform: translate3d(0, 2000px, 0); }
  100% {
    opacity: 1;
    -webkit-transform: none;
    transform: none; } }
.fadeInUpBig {
  -webkit-animation-name: fadeInUpBig;
  animation-name: fadeInUpBig; }

/**
* FadeOut Keyframes Animation
*/
@-webkit-keyframes fadeOut {
  0% {
    opacity: 1; }
  100% {
    opacity: 0; } }
@keyframes fadeOut {
  0% {
    opacity: 1; }
  100% {
    opacity: 0; } }
.fadeOut {
  -webkit-animation-name: fadeOut;
  animation-name: fadeOut; }

/**
* FadeOutDown Keyframes Animation
*/
@-webkit-keyframes fadeOutDown {
  0% {
    opacity: 1; }
  100% {
    opacity: 0;
    -webkit-transform: translate3d(0, 100%, 0);
    transform: translate3d(0, 100%, 0); } }
@keyframes fadeOutDown {
  0% {
    opacity: 1; }
  100% {
    opacity: 0;
    -webkit-transform: translate3d(0, 100%, 0);
    transform: translate3d(0, 100%, 0); } }
.fadeOutDown {
  -webkit-animation-name: fadeOutDown;
  animation-name: fadeOutDown; }

/**
* FadeOutDownBig Keyframes Animation
*/
@-webkit-keyframes fadeOutDownBig {
  0% {
    opacity: 1; }
  100% {
    opacity: 0;
    -webkit-transform: translate3d(0, 2000px, 0);
    transform: translate3d(0, 2000px, 0); } }
@keyframes fadeOutDownBig {
  0% {
    opacity: 1; }
  100% {
    opacity: 0;
    -webkit-transform: translate3d(0, 2000px, 0);
    transform: translate3d(0, 2000px, 0); } }
.fadeOutDownBig {
  -webkit-animation-name: fadeOutDownBig;
  animation-name: fadeOutDownBig; }

/**
* FadeOutLeft Keyframes Animation
*/
@-webkit-keyframes fadeOutLeft {
  0% {
    opacity: 1; }
  100% {
    opacity: 0;
    -webkit-transform: translate3d(-100%, 0, 0);
    transform: translate3d(-100%, 0, 0); } }
@keyframes fadeOutLeft {
  0% {
    opacity: 1; }
  100% {
    opacity: 0;
    -webkit-transform: translate3d(-100%, 0, 0);
    transform: translate3d(-100%, 0, 0); } }
.fadeOutLeft {
  -webkit-animation-name: fadeOutLeft;
  animation-name: fadeOutLeft; }

/**
* FadeOutLeftBig Keyframes Animation
*/
@-webkit-keyframes fadeOutLeftBig {
  0% {
    opacity: 1; }
  100% {
    opacity: 0;
    -webkit-transform: translate3d(-2000px, 0, 0);
    transform: translate3d(-2000px, 0, 0); } }
@keyframes fadeOutLeftBig {
  0% {
    opacity: 1; }
  100% {
    opacity: 0;
    -webkit-transform: translate3d(-2000px, 0, 0);
    transform: translate3d(-2000px, 0, 0); } }
.fadeOutLeftBig {
  -webkit-animation-name: fadeOutLeftBig;
  animation-name: fadeOutLeftBig; }

/**
* FadeOutRight Keyframes Animation
*/
@-webkit-keyframes fadeOutRight {
  0% {
    opacity: 1; }
  100% {
    opacity: 0;
    -webkit-transform: translate3d(100%, 0, 0);
    transform: translate3d(100%, 0, 0); } }
@keyframes fadeOutRight {
  0% {
    opacity: 1; }
  100% {
    opacity: 0;
    -webkit-transform: translate3d(100%, 0, 0);
    transform: translate3d(100%, 0, 0); } }
.fadeOutRight {
  -webkit-animation-name: fadeOutRight;
  animation-name: fadeOutRight; }

/**
* FadeOutRightBig Keyframes Animation
*/
@-webkit-keyframes fadeOutRightBig {
  0% {
    opacity: 1; }
  100% {
    opacity: 0;
    -webkit-transform: translate3d(2000px, 0, 0);
    transform: translate3d(2000px, 0, 0); } }
@keyframes fadeOutRightBig {
  0% {
    opacity: 1; }
  100% {
    opacity: 0;
    -webkit-transform: translate3d(2000px, 0, 0);
    transform: translate3d(2000px, 0, 0); } }
.fadeOutRightBig {
  -webkit-animation-name: fadeOutRightBig;
  animation-name: fadeOutRightBig; }

/**
* FadeOutUp Keyframes Animation
*/
@-webkit-keyframes fadeOutUp {
  0% {
    opacity: 1; }
  100% {
    opacity: 0;
    -webkit-transform: translate3d(0, -100%, 0);
    transform: translate3d(0, -100%, 0); } }
@keyframes fadeOutUp {
  0% {
    opacity: 1; }
  100% {
    opacity: 0;
    -webkit-transform: translate3d(0, -100%, 0);
    transform: translate3d(0, -100%, 0); } }
.fadeOutUp {
  -webkit-animation-name: fadeOutUp;
  animation-name: fadeOutUp; }

/**
* FadeOutUpBig Keyframes Animation
*/
@-webkit-keyframes fadeOutUpBig {
  0% {
    opacity: 1; }
  100% {
    opacity: 0;
    -webkit-transform: translate3d(0, -2000px, 0);
    transform: translate3d(0, -2000px, 0); } }
@keyframes fadeOutUpBig {
  0% {
    opacity: 1; }
  100% {
    opacity: 0;
    -webkit-transform: translate3d(0, -2000px, 0);
    transform: translate3d(0, -2000px, 0); } }
.fadeOutUpBig {
  -webkit-animation-name: fadeOutUpBig;
  animation-name: fadeOutUpBig; }

/**
* Flip Keyframes Animation
*/
@-webkit-keyframes flip {
  0% {
    -webkit-transform: perspective(400px) rotate3d(0, 1, 0, -360deg);
    transform: perspective(400px) rotate3d(0, 1, 0, -360deg);
    -webkit-animation-timing-function: ease-out;
    animation-timing-function: ease-out; }
  40% {
    -webkit-transform: perspective(400px) translate3d(0, 0, 150px) rotate3d(0, 1, 0, -190deg);
    transform: perspective(400px) translate3d(0, 0, 150px) rotate3d(0, 1, 0, -190deg);
    -webkit-animation-timing-function: ease-out;
    animation-timing-function: ease-out; }
  50% {
    -webkit-transform: perspective(400px) translate3d(0, 0, 150px) rotate3d(0, 1, 0, -170deg);
    transform: perspective(400px) translate3d(0, 0, 150px) rotate3d(0, 1, 0, -170deg);
    -webkit-animation-timing-function: ease-in;
    animation-timing-function: ease-in; }
  80% {
    -webkit-transform: perspective(400px) scale3d(0.95, 0.95, 0.95);
    transform: perspective(400px) scale3d(0.95, 0.95, 0.95);
    -webkit-animation-timing-function: ease-in;
    animation-timing-function: ease-in; }
  100% {
    -webkit-transform: perspective(400px);
    transform: perspective(400px);
    -webkit-animation-timing-function: ease-in;
    animation-timing-function: ease-in; } }
@keyframes flip {
  0% {
    -webkit-transform: perspective(400px) rotate3d(0, 1, 0, -360deg);
    transform: perspective(400px) rotate3d(0, 1, 0, -360deg);
    -webkit-animation-timing-function: ease-out;
    animation-timing-function: ease-out; }
  40% {
    -webkit-transform: perspective(400px) translate3d(0, 0, 150px) rotate3d(0, 1, 0, -190deg);
    transform: perspective(400px) translate3d(0, 0, 150px) rotate3d(0, 1, 0, -190deg);
    -webkit-animation-timing-function: ease-out;
    animation-timing-function: ease-out; }
  50% {
    -webkit-transform: perspective(400px) translate3d(0, 0, 150px) rotate3d(0, 1, 0, -170deg);
    transform: perspective(400px) translate3d(0, 0, 150px) rotate3d(0, 1, 0, -170deg);
    -webkit-animation-timing-function: ease-in;
    animation-timing-function: ease-in; }
  80% {
    -webkit-transform: perspective(400px) scale3d(0.95, 0.95, 0.95);
    transform: perspective(400px) scale3d(0.95, 0.95, 0.95);
    -webkit-animation-timing-function: ease-in;
    animation-timing-function: ease-in; }
  100% {
    -webkit-transform: perspective(400px);
    transform: perspective(400px);
    -webkit-animation-timing-function: ease-in;
    animation-timing-function: ease-in; } }
.animated.flip {
  -webkit-backface-visibility: visible;
  backface-visibility: visible;
  -webkit-animation-name: flip;
  animation-name: flip; }

/**
* FlipInX Keyframes Animation
*/
@-webkit-keyframes flipInX {
  0% {
    -webkit-transform: perspective(400px) rotate3d(1, 0, 0, 90deg);
    transform: perspective(400px) rotate3d(1, 0, 0, 90deg);
    -webkit-transition-timing-function: ease-in;
    transition-timing-function: ease-in;
    opacity: 0; }
  40% {
    -webkit-transform: perspective(400px) rotate3d(1, 0, 0, -20deg);
    transform: perspective(400px) rotate3d(1, 0, 0, -20deg);
    -webkit-transition-timing-function: ease-in;
    transition-timing-function: ease-in; }
  60% {
    -webkit-transform: perspective(400px) rotate3d(1, 0, 0, 10deg);
    transform: perspective(400px) rotate3d(1, 0, 0, 10deg);
    opacity: 1; }
  80% {
    -webkit-transform: perspective(400px) rotate3d(1, 0, 0, -5deg);
    transform: perspective(400px) rotate3d(1, 0, 0, -5deg); }
  100% {
    -webkit-transform: perspective(400px);
    transform: perspective(400px); } }
@keyframes flipInX {
  0% {
    -webkit-transform: perspective(400px) rotate3d(1, 0, 0, 90deg);
    transform: perspective(400px) rotate3d(1, 0, 0, 90deg);
    -webkit-transition-timing-function: ease-in;
    transition-timing-function: ease-in;
    opacity: 0; }
  40% {
    -webkit-transform: perspective(400px) rotate3d(1, 0, 0, -20deg);
    transform: perspective(400px) rotate3d(1, 0, 0, -20deg);
    -webkit-transition-timing-function: ease-in;
    transition-timing-function: ease-in; }
  60% {
    -webkit-transform: perspective(400px) rotate3d(1, 0, 0, 10deg);
    transform: perspective(400px) rotate3d(1, 0, 0, 10deg);
    opacity: 1; }
  80% {
    -webkit-transform: perspective(400px) rotate3d(1, 0, 0, -5deg);
    transform: perspective(400px) rotate3d(1, 0, 0, -5deg); }
  100% {
    -webkit-transform: perspective(400px);
    transform: perspective(400px); } }
.flipInX {
  -webkit-backface-visibility: visible !important;
  backface-visibility: visible !important;
  -webkit-animation-name: flipInX;
  animation-name: flipInX; }

/**
* FlipInY Keyframes Animation
*/
@-webkit-keyframes flipInY {
  0% {
    -webkit-transform: perspective(400px) rotate3d(0, 1, 0, 90deg);
    transform: perspective(400px) rotate3d(0, 1, 0, 90deg);
    -webkit-transition-timing-function: ease-in;
    transition-timing-function: ease-in;
    opacity: 0; }
  40% {
    -webkit-transform: perspective(400px) rotate3d(0, 1, 0, -20deg);
    transform: perspective(400px) rotate3d(0, 1, 0, -20deg);
    -webkit-transition-timing-function: ease-in;
    transition-timing-function: ease-in; }
  60% {
    -webkit-transform: perspective(400px) rotate3d(0, 1, 0, 10deg);
    transform: perspective(400px) rotate3d(0, 1, 0, 10deg);
    opacity: 1; }
  80% {
    -webkit-transform: perspective(400px) rotate3d(0, 1, 0, -5deg);
    transform: perspective(400px) rotate3d(0, 1, 0, -5deg); }
  100% {
    -webkit-transform: perspective(400px);
    transform: perspective(400px); } }
@keyframes flipInY {
  0% {
    -webkit-transform: perspective(400px) rotate3d(0, 1, 0, 90deg);
    transform: perspective(400px) rotate3d(0, 1, 0, 90deg);
    -webkit-transition-timing-function: ease-in;
    transition-timing-function: ease-in;
    opacity: 0; }
  40% {
    -webkit-transform: perspective(400px) rotate3d(0, 1, 0, -20deg);
    transform: perspective(400px) rotate3d(0, 1, 0, -20deg);
    -webkit-transition-timing-function: ease-in;
    transition-timing-function: ease-in; }
  60% {
    -webkit-transform: perspective(400px) rotate3d(0, 1, 0, 10deg);
    transform: perspective(400px) rotate3d(0, 1, 0, 10deg);
    opacity: 1; }
  80% {
    -webkit-transform: perspective(400px) rotate3d(0, 1, 0, -5deg);
    transform: perspective(400px) rotate3d(0, 1, 0, -5deg); }
  100% {
    -webkit-transform: perspective(400px);
    transform: perspective(400px); } }
.flipInY {
  -webkit-backface-visibility: visible !important;
  backface-visibility: visible !important;
  -webkit-animation-name: flipInY;
  animation-name: flipInY; }

/**
* FlipOutX Keyframes Animation
*/
@-webkit-keyframes flipOutX {
  0% {
    -webkit-transform: perspective(400px);
    transform: perspective(400px); }
  30% {
    -webkit-transform: perspective(400px) rotate3d(1, 0, 0, -20deg);
    transform: perspective(400px) rotate3d(1, 0, 0, -20deg);
    opacity: 1; }
  100% {
    -webkit-transform: perspective(400px) rotate3d(1, 0, 0, 90deg);
    transform: perspective(400px) rotate3d(1, 0, 0, 90deg);
    opacity: 0; } }
@keyframes flipOutX {
  0% {
    -webkit-transform: perspective(400px);
    transform: perspective(400px); }
  30% {
    -webkit-transform: perspective(400px) rotate3d(1, 0, 0, -20deg);
    transform: perspective(400px) rotate3d(1, 0, 0, -20deg);
    opacity: 1; }
  100% {
    -webkit-transform: perspective(400px) rotate3d(1, 0, 0, 90deg);
    transform: perspective(400px) rotate3d(1, 0, 0, 90deg);
    opacity: 0; } }
.flipOutX {
  -webkit-animation-name: flipOutX;
  animation-name: flipOutX;
  -webkit-animation-duration: .75s;
  animation-duration: .75s;
  -webkit-backface-visibility: visible !important;
  backface-visibility: visible !important; }

/**
* FlipOutY Keyframes Animation
*/
@-webkit-keyframes flipOutY {
  0% {
    -webkit-transform: perspective(400px);
    transform: perspective(400px); }
  30% {
    -webkit-transform: perspective(400px) rotate3d(0, 1, 0, -15deg);
    transform: perspective(400px) rotate3d(0, 1, 0, -15deg);
    opacity: 1; }
  100% {
    -webkit-transform: perspective(400px) rotate3d(0, 1, 0, 90deg);
    transform: perspective(400px) rotate3d(0, 1, 0, 90deg);
    opacity: 0; } }
@keyframes flipOutY {
  0% {
    -webkit-transform: perspective(400px);
    transform: perspective(400px); }
  30% {
    -webkit-transform: perspective(400px) rotate3d(0, 1, 0, -15deg);
    transform: perspective(400px) rotate3d(0, 1, 0, -15deg);
    opacity: 1; }
  100% {
    -webkit-transform: perspective(400px) rotate3d(0, 1, 0, 90deg);
    transform: perspective(400px) rotate3d(0, 1, 0, 90deg);
    opacity: 0; } }
.flipOutY {
  -webkit-backface-visibility: visible !important;
  backface-visibility: visible !important;
  -webkit-animation-name: flipOutY;
  animation-name: flipOutY;
  -webkit-animation-duration: .75s;
  animation-duration: .75s; }

/**
* LightSpeedIn Keyframes Animation
*/
@-webkit-keyframes lightSpeedIn {
  0% {
    -webkit-transform: translate3d(100%, 0, 0) skewX(-30deg);
    transform: translate3d(100%, 0, 0) skewX(-30deg);
    opacity: 0; }
  60% {
    -webkit-transform: skewX(20deg);
    transform: skewX(20deg);
    opacity: 1; }
  80% {
    -webkit-transform: skewX(-5deg);
    transform: skewX(-5deg);
    opacity: 1; }
  100% {
    -webkit-transform: none;
    transform: none;
    opacity: 1; } }
@keyframes lightSpeedIn {
  0% {
    -webkit-transform: translate3d(100%, 0, 0) skewX(-30deg);
    transform: translate3d(100%, 0, 0) skewX(-30deg);
    opacity: 0; }
  60% {
    -webkit-transform: skewX(20deg);
    transform: skewX(20deg);
    opacity: 1; }
  80% {
    -webkit-transform: skewX(-5deg);
    transform: skewX(-5deg);
    opacity: 1; }
  100% {
    -webkit-transform: none;
    transform: none;
    opacity: 1; } }
.lightSpeedIn {
  -webkit-animation-name: lightSpeedIn;
  animation-name: lightSpeedIn;
  -webkit-animation-timing-function: ease-out;
  animation-timing-function: ease-out; }

/**
* LightSpeedOut Keyframes Animation
*/
@-webkit-keyframes lightSpeedOut {
  0% {
    opacity: 1; }
  100% {
    -webkit-transform: translate3d(100%, 0, 0) skewX(30deg);
    transform: translate3d(100%, 0, 0) skewX(30deg);
    opacity: 0; } }
@keyframes lightSpeedOut {
  0% {
    opacity: 1; }
  100% {
    -webkit-transform: translate3d(100%, 0, 0) skewX(30deg);
    transform: translate3d(100%, 0, 0) skewX(30deg);
    opacity: 0; } }
.lightSpeedOut {
  -webkit-animation-name: lightSpeedOut;
  animation-name: lightSpeedOut;
  -webkit-animation-timing-function: ease-in;
  animation-timing-function: ease-in; }

/**
* RotateIn Keyframes Animation
*/
@-webkit-keyframes rotateIn {
  0% {
    -webkit-transform-origin: center;
    transform-origin: center;
    -webkit-transform: rotate3d(0, 0, 1, -200deg);
    transform: rotate3d(0, 0, 1, -200deg);
    opacity: 0; }
  100% {
    -webkit-transform-origin: center;
    transform-origin: center;
    -webkit-transform: none;
    transform: none;
    opacity: 1; } }
@keyframes rotateIn {
  0% {
    -webkit-transform-origin: center;
    transform-origin: center;
    -webkit-transform: rotate3d(0, 0, 1, -200deg);
    transform: rotate3d(0, 0, 1, -200deg);
    opacity: 0; }
  100% {
    -webkit-transform-origin: center;
    transform-origin: center;
    -webkit-transform: none;
    transform: none;
    opacity: 1; } }
.rotateIn {
  -webkit-animation-name: rotateIn;
  animation-name: rotateIn; }

/**
* RotateInDownLeft Keyframes Animation
*/
@-webkit-keyframes rotateInDownLeft {
  0% {
    -webkit-transform-origin: left bottom;
    transform-origin: left bottom;
    -webkit-transform: rotate3d(0, 0, 1, -45deg);
    transform: rotate3d(0, 0, 1, -45deg);
    opacity: 0; }
  100% {
    -webkit-transform-origin: left bottom;
    transform-origin: left bottom;
    -webkit-transform: none;
    transform: none;
    opacity: 1; } }
@keyframes rotateInDownLeft {
  0% {
    -webkit-transform-origin: left bottom;
    transform-origin: left bottom;
    -webkit-transform: rotate3d(0, 0, 1, -45deg);
    transform: rotate3d(0, 0, 1, -45deg);
    opacity: 0; }
  100% {
    -webkit-transform-origin: left bottom;
    transform-origin: left bottom;
    -webkit-transform: none;
    transform: none;
    opacity: 1; } }
.rotateInDownLeft {
  -webkit-animation-name: rotateInDownLeft;
  animation-name: rotateInDownLeft; }

/**
* RotateInDownRight Keyframes Animation
*/
@-webkit-keyframes rotateInDownRight {
  0% {
    -webkit-transform-origin: right bottom;
    transform-origin: right bottom;
    -webkit-transform: rotate3d(0, 0, 1, 45deg);
    transform: rotate3d(0, 0, 1, 45deg);
    opacity: 0; }
  100% {
    -webkit-transform-origin: right bottom;
    transform-origin: right bottom;
    -webkit-transform: none;
    transform: none;
    opacity: 1; } }
@keyframes rotateInDownRight {
  0% {
    -webkit-transform-origin: right bottom;
    transform-origin: right bottom;
    -webkit-transform: rotate3d(0, 0, 1, 45deg);
    transform: rotate3d(0, 0, 1, 45deg);
    opacity: 0; }
  100% {
    -webkit-transform-origin: right bottom;
    transform-origin: right bottom;
    -webkit-transform: none;
    transform: none;
    opacity: 1; } }
.rotateInDownRight {
  -webkit-animation-name: rotateInDownRight;
  animation-name: rotateInDownRight; }

/**
* RotateInUpLeft Keyframes Animation
*/
@-webkit-keyframes rotateInUpLeft {
  0% {
    -webkit-transform-origin: left bottom;
    transform-origin: left bottom;
    -webkit-transform: rotate3d(0, 0, 1, 45deg);
    transform: rotate3d(0, 0, 1, 45deg);
    opacity: 0; }
  100% {
    -webkit-transform-origin: left bottom;
    transform-origin: left bottom;
    -webkit-transform: none;
    transform: none;
    opacity: 1; } }
@keyframes rotateInUpLeft {
  0% {
    -webkit-transform-origin: left bottom;
    transform-origin: left bottom;
    -webkit-transform: rotate3d(0, 0, 1, 45deg);
    transform: rotate3d(0, 0, 1, 45deg);
    opacity: 0; }
  100% {
    -webkit-transform-origin: left bottom;
    transform-origin: left bottom;
    -webkit-transform: none;
    transform: none;
    opacity: 1; } }
.rotateInUpLeft {
  -webkit-animation-name: rotateInUpLeft;
  animation-name: rotateInUpLeft; }

/**
* RotateInUpRight Keyframes Animation
*/
@-webkit-keyframes rotateInUpRight {
  0% {
    -webkit-transform-origin: right bottom;
    transform-origin: right bottom;
    -webkit-transform: rotate3d(0, 0, 1, -90deg);
    transform: rotate3d(0, 0, 1, -90deg);
    opacity: 0; }
  100% {
    -webkit-transform-origin: right bottom;
    transform-origin: right bottom;
    -webkit-transform: none;
    transform: none;
    opacity: 1; } }
@keyframes rotateInUpRight {
  0% {
    -webkit-transform-origin: right bottom;
    transform-origin: right bottom;
    -webkit-transform: rotate3d(0, 0, 1, -90deg);
    transform: rotate3d(0, 0, 1, -90deg);
    opacity: 0; }
  100% {
    -webkit-transform-origin: right bottom;
    transform-origin: right bottom;
    -webkit-transform: none;
    transform: none;
    opacity: 1; } }
.rotateInUpRight {
  -webkit-animation-name: rotateInUpRight;
  animation-name: rotateInUpRight; }

/**
* RotateOut Keyframes Animation
*/
@-webkit-keyframes rotateOut {
  0% {
    -webkit-transform-origin: center;
    transform-origin: center;
    opacity: 1; }
  100% {
    -webkit-transform-origin: center;
    transform-origin: center;
    -webkit-transform: rotate3d(0, 0, 1, 200deg);
    transform: rotate3d(0, 0, 1, 200deg);
    opacity: 0; } }
@keyframes rotateOut {
  0% {
    -webkit-transform-origin: center;
    transform-origin: center;
    opacity: 1; }
  100% {
    -webkit-transform-origin: center;
    transform-origin: center;
    -webkit-transform: rotate3d(0, 0, 1, 200deg);
    transform: rotate3d(0, 0, 1, 200deg);
    opacity: 0; } }
.rotateOut {
  -webkit-animation-name: rotateOut;
  animation-name: rotateOut; }

/**
* RotateOutDownLeft Keyframes Animation
*/
@-webkit-keyframes rotateOutDownLeft {
  0% {
    -webkit-transform-origin: left bottom;
    transform-origin: left bottom;
    opacity: 1; }
  100% {
    -webkit-transform-origin: left bottom;
    transform-origin: left bottom;
    -webkit-transform: rotate3d(0, 0, 1, 45deg);
    transform: rotate3d(0, 0, 1, 45deg);
    opacity: 0; } }
@keyframes rotateOutDownLeft {
  0% {
    -webkit-transform-origin: left bottom;
    transform-origin: left bottom;
    opacity: 1; }
  100% {
    -webkit-transform-origin: left bottom;
    transform-origin: left bottom;
    -webkit-transform: rotate3d(0, 0, 1, 45deg);
    transform: rotate3d(0, 0, 1, 45deg);
    opacity: 0; } }
.rotateOutDownLeft {
  -webkit-animation-name: rotateOutDownLeft;
  animation-name: rotateOutDownLeft; }

/**
* RotateOutDownRight Keyframes Animation
*/
@-webkit-keyframes rotateOutDownRight {
  0% {
    -webkit-transform-origin: right bottom;
    transform-origin: right bottom;
    opacity: 1; }
  100% {
    -webkit-transform-origin: right bottom;
    transform-origin: right bottom;
    -webkit-transform: rotate3d(0, 0, 1, -45deg);
    transform: rotate3d(0, 0, 1, -45deg);
    opacity: 0; } }
@keyframes rotateOutDownRight {
  0% {
    -webkit-transform-origin: right bottom;
    transform-origin: right bottom;
    opacity: 1; }
  100% {
    -webkit-transform-origin: right bottom;
    transform-origin: right bottom;
    -webkit-transform: rotate3d(0, 0, 1, -45deg);
    transform: rotate3d(0, 0, 1, -45deg);
    opacity: 0; } }
.rotateOutDownRight {
  -webkit-animation-name: rotateOutDownRight;
  animation-name: rotateOutDownRight; }

/**
* RotateOutUpLeft Keyframes Animation
*/
@-webkit-keyframes rotateOutUpLeft {
  0% {
    -webkit-transform-origin: left bottom;
    transform-origin: left bottom;
    opacity: 1; }
  100% {
    -webkit-transform-origin: left bottom;
    transform-origin: left bottom;
    -webkit-transform: rotate3d(0, 0, 1, -45deg);
    transform: rotate3d(0, 0, 1, -45deg);
    opacity: 0; } }
@keyframes rotateOutUpLeft {
  0% {
    -webkit-transform-origin: left bottom;
    transform-origin: left bottom;
    opacity: 1; }
  100% {
    -webkit-transform-origin: left bottom;
    transform-origin: left bottom;
    -webkit-transform: rotate3d(0, 0, 1, -45deg);
    transform: rotate3d(0, 0, 1, -45deg);
    opacity: 0; } }
.rotateOutUpLeft {
  -webkit-animation-name: rotateOutUpLeft;
  animation-name: rotateOutUpLeft; }

/**
* RotateOutUpRight Keyframes Animation
*/
@-webkit-keyframes rotateOutUpRight {
  0% {
    -webkit-transform-origin: right bottom;
    transform-origin: right bottom;
    opacity: 1; }
  100% {
    -webkit-transform-origin: right bottom;
    transform-origin: right bottom;
    -webkit-transform: rotate3d(0, 0, 1, 90deg);
    transform: rotate3d(0, 0, 1, 90deg);
    opacity: 0; } }
@keyframes rotateOutUpRight {
  0% {
    -webkit-transform-origin: right bottom;
    transform-origin: right bottom;
    opacity: 1; }
  100% {
    -webkit-transform-origin: right bottom;
    transform-origin: right bottom;
    -webkit-transform: rotate3d(0, 0, 1, 90deg);
    transform: rotate3d(0, 0, 1, 90deg);
    opacity: 0; } }
.rotateOutUpRight {
  -webkit-animation-name: rotateOutUpRight;
  animation-name: rotateOutUpRight; }

/**
* Hinge Keyframes Animation
*/
@-webkit-keyframes hinge {
  0% {
    -webkit-transform-origin: top left;
    transform-origin: top left;
    -webkit-animation-timing-function: ease-in-out;
    animation-timing-function: ease-in-out; }
  20%, 60% {
    -webkit-transform: rotate3d(0, 0, 1, 80deg);
    transform: rotate3d(0, 0, 1, 80deg);
    -webkit-transform-origin: top left;
    transform-origin: top left;
    -webkit-animation-timing-function: ease-in-out;
    animation-timing-function: ease-in-out; }
  40%, 80% {
    -webkit-transform: rotate3d(0, 0, 1, 60deg);
    transform: rotate3d(0, 0, 1, 60deg);
    -webkit-transform-origin: top left;
    transform-origin: top left;
    -webkit-animation-timing-function: ease-in-out;
    animation-timing-function: ease-in-out;
    opacity: 1; }
  100% {
    -webkit-transform: translate3d(0, 700px, 0);
    transform: translate3d(0, 700px, 0);
    opacity: 0; } }
@keyframes hinge {
  0% {
    -webkit-transform-origin: top left;
    transform-origin: top left;
    -webkit-animation-timing-function: ease-in-out;
    animation-timing-function: ease-in-out; }
  20%, 60% {
    -webkit-transform: rotate3d(0, 0, 1, 80deg);
    transform: rotate3d(0, 0, 1, 80deg);
    -webkit-transform-origin: top left;
    transform-origin: top left;
    -webkit-animation-timing-function: ease-in-out;
    animation-timing-function: ease-in-out; }
  40%, 80% {
    -webkit-transform: rotate3d(0, 0, 1, 60deg);
    transform: rotate3d(0, 0, 1, 60deg);
    -webkit-transform-origin: top left;
    transform-origin: top left;
    -webkit-animation-timing-function: ease-in-out;
    animation-timing-function: ease-in-out;
    opacity: 1; }
  100% {
    -webkit-transform: translate3d(0, 700px, 0);
    transform: translate3d(0, 700px, 0);
    opacity: 0; } }
.hinge {
  -webkit-animation-name: hinge;
  animation-name: hinge; }

/**
* RollIn Keyframes Animation
*
* @author Nick Pettit
* @link https://github.com/nickpettit/glide
*/
@-webkit-keyframes rollIn {
  0% {
    opacity: 0;
    -webkit-transform: translate3d(-100%, 0, 0) rotate3d(0, 0, 1, -120deg);
    transform: translate3d(-100%, 0, 0) rotate3d(0, 0, 1, -120deg); }
  100% {
    opacity: 1;
    -webkit-transform: none;
    transform: none; } }
@keyframes rollIn {
  0% {
    opacity: 0;
    -webkit-transform: translate3d(-100%, 0, 0) rotate3d(0, 0, 1, -120deg);
    -ms-transform: translate3d(-100%, 0, 0) rotate3d(0, 0, 1, -120deg);
    transform: translate3d(-100%, 0, 0) rotate3d(0, 0, 1, -120deg); }
  100% {
    opacity: 1;
    -webkit-transform: none;
    -ms-transform: none;
    transform: none; } }
.rollIn {
  -webkit-animation-name: rollIn;
  animation-name: rollIn; }

/**
* RollOut Keyframes Animation
*
* @author Nick Pettit
* @link https://github.com/nickpettit/glide
*/
@-webkit-keyframes rollOut {
  0% {
    opacity: 1; }
  100% {
    opacity: 0;
    -webkit-transform: translate3d(100%, 0, 0) rotate3d(0, 0, 1, 120deg);
    transform: translate3d(100%, 0, 0) rotate3d(0, 0, 1, 120deg); } }
@keyframes rollOut {
  0% {
    opacity: 1; }
  100% {
    opacity: 0;
    -webkit-transform: translate3d(100%, 0, 0) rotate3d(0, 0, 1, 120deg);
    transform: translate3d(100%, 0, 0) rotate3d(0, 0, 1, 120deg); } }
.rollOut {
  -webkit-animation-name: rollOut;
  animation-name: rollOut; }

/**
* ZoomIn Keyframes Animation
*/
@-webkit-keyframes zoomIn {
  0% {
    opacity: 0;
    -webkit-transform: scale3d(0.3, 0.3, 0.3);
    transform: scale3d(0.3, 0.3, 0.3); }
  50% {
    opacity: 1; } }
@keyframes zoomIn {
  0% {
    opacity: 0;
    -webkit-transform: scale3d(0.3, 0.3, 0.3);
    transform: scale3d(0.3, 0.3, 0.3); }
  50% {
    opacity: 1; } }
.zoomIn {
  -webkit-animation-name: zoomIn;
  animation-name: zoomIn; }

/**
* ZoomInDown Keyframes Animation
*/
@-webkit-keyframes zoomInDown {
  0% {
    opacity: 0;
    -webkit-transform: scale3d(0.1, 0.1, 0.1) translate3d(0, -1000px, 0);
    transform: scale3d(0.1, 0.1, 0.1) translate3d(0, -1000px, 0);
    -webkit-animation-timing-function: cubic-bezier(0.55, 0.055, 0.675, 0.19);
    animation-timing-function: cubic-bezier(0.55, 0.055, 0.675, 0.19); }
  60% {
    opacity: 1;
    -webkit-transform: scale3d(0.475, 0.475, 0.475) translate3d(0, 60px, 0);
    transform: scale3d(0.475, 0.475, 0.475) translate3d(0, 60px, 0);
    -webkit-animation-timing-function: cubic-bezier(0.175, 0.885, 0.32, 1);
    animation-timing-function: cubic-bezier(0.175, 0.885, 0.32, 1); } }
@keyframes zoomInDown {
  0% {
    opacity: 0;
    -webkit-transform: scale3d(0.1, 0.1, 0.1) translate3d(0, -1000px, 0);
    transform: scale3d(0.1, 0.1, 0.1) translate3d(0, -1000px, 0);
    -webkit-animation-timing-function: cubic-bezier(0.55, 0.055, 0.675, 0.19);
    animation-timing-function: cubic-bezier(0.55, 0.055, 0.675, 0.19); }
  60% {
    opacity: 1;
    -webkit-transform: scale3d(0.475, 0.475, 0.475) translate3d(0, 60px, 0);
    transform: scale3d(0.475, 0.475, 0.475) translate3d(0, 60px, 0);
    -webkit-animation-timing-function: cubic-bezier(0.175, 0.885, 0.32, 1);
    animation-timing-function: cubic-bezier(0.175, 0.885, 0.32, 1); } }
.zoomInDown {
  -webkit-animation-name: zoomInDown;
  animation-name: zoomInDown; }

/**
* ZoomInLeft Keyframes Animation
*/
@-webkit-keyframes zoomInLeft {
  0% {
    opacity: 0;
    -webkit-transform: scale3d(0.1, 0.1, 0.1) translate3d(-1000px, 0, 0);
    transform: scale3d(0.1, 0.1, 0.1) translate3d(-1000px, 0, 0);
    -webkit-animation-timing-function: cubic-bezier(0.55, 0.055, 0.675, 0.19);
    animation-timing-function: cubic-bezier(0.55, 0.055, 0.675, 0.19); }
  60% {
    opacity: 1;
    -webkit-transform: scale3d(0.475, 0.475, 0.475) translate3d(10px, 0, 0);
    transform: scale3d(0.475, 0.475, 0.475) translate3d(10px, 0, 0);
    -webkit-animation-timing-function: cubic-bezier(0.175, 0.885, 0.32, 1);
    animation-timing-function: cubic-bezier(0.175, 0.885, 0.32, 1); } }
@keyframes zoomInLeft {
  0% {
    opacity: 0;
    -webkit-transform: scale3d(0.1, 0.1, 0.1) translate3d(-1000px, 0, 0);
    transform: scale3d(0.1, 0.1, 0.1) translate3d(-1000px, 0, 0);
    -webkit-animation-timing-function: cubic-bezier(0.55, 0.055, 0.675, 0.19);
    animation-timing-function: cubic-bezier(0.55, 0.055, 0.675, 0.19); }
  60% {
    opacity: 1;
    -webkit-transform: scale3d(0.475, 0.475, 0.475) translate3d(10px, 0, 0);
    transform: scale3d(0.475, 0.475, 0.475) translate3d(10px, 0, 0);
    -webkit-animation-timing-function: cubic-bezier(0.175, 0.885, 0.32, 1);
    animation-timing-function: cubic-bezier(0.175, 0.885, 0.32, 1); } }
.zoomInLeft {
  -webkit-animation-name: zoomInLeft;
  animation-name: zoomInLeft; }

/**
* ZoomInRight Keyframes Animation
*/
@-webkit-keyframes zoomInRight {
  0% {
    opacity: 0;
    -webkit-transform: scale3d(0.1, 0.1, 0.1) translate3d(1000px, 0, 0);
    transform: scale3d(0.1, 0.1, 0.1) translate3d(1000px, 0, 0);
    -webkit-animation-timing-function: cubic-bezier(0.55, 0.055, 0.675, 0.19);
    animation-timing-function: cubic-bezier(0.55, 0.055, 0.675, 0.19); }
  60% {
    opacity: 1;
    -webkit-transform: scale3d(0.475, 0.475, 0.475) translate3d(-10px, 0, 0);
    transform: scale3d(0.475, 0.475, 0.475) translate3d(-10px, 0, 0);
    -webkit-animation-timing-function: cubic-bezier(0.175, 0.885, 0.32, 1);
    animation-timing-function: cubic-bezier(0.175, 0.885, 0.32, 1); } }
@keyframes zoomInRight {
  0% {
    opacity: 0;
    -webkit-transform: scale3d(0.1, 0.1, 0.1) translate3d(1000px, 0, 0);
    transform: scale3d(0.1, 0.1, 0.1) translate3d(1000px, 0, 0);
    -webkit-animation-timing-function: cubic-bezier(0.55, 0.055, 0.675, 0.19);
    animation-timing-function: cubic-bezier(0.55, 0.055, 0.675, 0.19); }
  60% {
    opacity: 1;
    -webkit-transform: scale3d(0.475, 0.475, 0.475) translate3d(-10px, 0, 0);
    transform: scale3d(0.475, 0.475, 0.475) translate3d(-10px, 0, 0);
    -webkit-animation-timing-function: cubic-bezier(0.175, 0.885, 0.32, 1);
    animation-timing-function: cubic-bezier(0.175, 0.885, 0.32, 1); } }
.zoomInRight {
  -webkit-animation-name: zoomInRight;
  animation-name: zoomInRight; }

/**
* ZoomInUp Keyframes Animation
*/
@-webkit-keyframes zoomInUp {
  0% {
    opacity: 0;
    -webkit-transform: scale3d(0.1, 0.1, 0.1) translate3d(0, 1000px, 0);
    transform: scale3d(0.1, 0.1, 0.1) translate3d(0, 1000px, 0);
    -webkit-animation-timing-function: cubic-bezier(0.55, 0.055, 0.675, 0.19);
    animation-timing-function: cubic-bezier(0.55, 0.055, 0.675, 0.19); }
  60% {
    opacity: 1;
    -webkit-transform: scale3d(0.475, 0.475, 0.475) translate3d(0, -60px, 0);
    transform: scale3d(0.475, 0.475, 0.475) translate3d(0, -60px, 0);
    -webkit-animation-timing-function: cubic-bezier(0.175, 0.885, 0.32, 1);
    animation-timing-function: cubic-bezier(0.175, 0.885, 0.32, 1); } }
@keyframes zoomInUp {
  0% {
    opacity: 0;
    -webkit-transform: scale3d(0.1, 0.1, 0.1) translate3d(0, 1000px, 0);
    transform: scale3d(0.1, 0.1, 0.1) translate3d(0, 1000px, 0);
    -webkit-animation-timing-function: cubic-bezier(0.55, 0.055, 0.675, 0.19);
    animation-timing-function: cubic-bezier(0.55, 0.055, 0.675, 0.19); }
  60% {
    opacity: 1;
    -webkit-transform: scale3d(0.475, 0.475, 0.475) translate3d(0, -60px, 0);
    transform: scale3d(0.475, 0.475, 0.475) translate3d(0, -60px, 0);
    -webkit-animation-timing-function: cubic-bezier(0.175, 0.885, 0.32, 1);
    animation-timing-function: cubic-bezier(0.175, 0.885, 0.32, 1); } }
.zoomInUp {
  -webkit-animation-name: zoomInUp;
  animation-name: zoomInUp; }

/**
* ZoomOut Keyframes Animation
*/
@-webkit-keyframes zoomOut {
  0% {
    opacity: 1; }
  50% {
    opacity: 0;
    -webkit-transform: scale3d(0.3, 0.3, 0.3);
    transform: scale3d(0.3, 0.3, 0.3); }
  100% {
    opacity: 0; } }
@keyframes zoomOut {
  0% {
    opacity: 1; }
  50% {
    opacity: 0;
    -webkit-transform: scale3d(0.3, 0.3, 0.3);
    transform: scale3d(0.3, 0.3, 0.3); }
  100% {
    opacity: 0; } }
.zoomOut {
  -webkit-animation-name: zoomOut;
  animation-name: zoomOut; }

/**
* ZoomOutDown Keyframes Animation
*/
@-webkit-keyframes zoomOutDown {
  40% {
    opacity: 1;
    -webkit-transform: scale3d(0.475, 0.475, 0.475) translate3d(0, -60px, 0);
    transform: scale3d(0.475, 0.475, 0.475) translate3d(0, -60px, 0);
    -webkit-animation-timing-function: cubic-bezier(0.55, 0.055, 0.675, 0.19);
    animation-timing-function: cubic-bezier(0.55, 0.055, 0.675, 0.19); }
  100% {
    opacity: 0;
    -webkit-transform: scale3d(0.1, 0.1, 0.1) translate3d(0, 2000px, 0);
    transform: scale3d(0.1, 0.1, 0.1) translate3d(0, 2000px, 0);
    -webkit-transform-origin: center bottom;
    transform-origin: center bottom;
    -webkit-animation-timing-function: cubic-bezier(0.175, 0.885, 0.32, 1);
    animation-timing-function: cubic-bezier(0.175, 0.885, 0.32, 1); } }
@keyframes zoomOutDown {
  40% {
    opacity: 1;
    -webkit-transform: scale3d(0.475, 0.475, 0.475) translate3d(0, -60px, 0);
    transform: scale3d(0.475, 0.475, 0.475) translate3d(0, -60px, 0);
    -webkit-animation-timing-function: cubic-bezier(0.55, 0.055, 0.675, 0.19);
    animation-timing-function: cubic-bezier(0.55, 0.055, 0.675, 0.19); }
  100% {
    opacity: 0;
    -webkit-transform: scale3d(0.1, 0.1, 0.1) translate3d(0, 2000px, 0);
    transform: scale3d(0.1, 0.1, 0.1) translate3d(0, 2000px, 0);
    -webkit-transform-origin: center bottom;
    transform-origin: center bottom;
    -webkit-animation-timing-function: cubic-bezier(0.175, 0.885, 0.32, 1);
    animation-timing-function: cubic-bezier(0.175, 0.885, 0.32, 1); } }
.zoomOutDown {
  -webkit-animation-name: zoomOutDown;
  animation-name: zoomOutDown; }

/**
* ZoomOutLeft Keyframes Animation
*/
@-webkit-keyframes zoomOutLeft {
  40% {
    opacity: 1;
    -webkit-transform: scale3d(0.475, 0.475, 0.475) translate3d(42px, 0, 0);
    transform: scale3d(0.475, 0.475, 0.475) translate3d(42px, 0, 0); }
  100% {
    opacity: 0;
    -webkit-transform: scale(0.1) translate3d(-2000px, 0, 0);
    transform: scale(0.1) translate3d(-2000px, 0, 0);
    -webkit-transform-origin: left center;
    transform-origin: left center; } }
@keyframes zoomOutLeft {
  40% {
    opacity: 1;
    -webkit-transform: scale3d(0.475, 0.475, 0.475) translate3d(42px, 0, 0);
    transform: scale3d(0.475, 0.475, 0.475) translate3d(42px, 0, 0); }
  100% {
    opacity: 0;
    -webkit-transform: scale(0.1) translate3d(-2000px, 0, 0);
    transform: scale(0.1) translate3d(-2000px, 0, 0);
    -webkit-transform-origin: left center;
    transform-origin: left center; } }
.zoomOutLeft {
  -webkit-animation-name: zoomOutLeft;
  animation-name: zoomOutLeft; }

/**
* ZoomOutRight Keyframes Animation
*/
@-webkit-keyframes zoomOutRight {
  40% {
    opacity: 1;
    -webkit-transform: scale3d(0.475, 0.475, 0.475) translate3d(-42px, 0, 0);
    transform: scale3d(0.475, 0.475, 0.475) translate3d(-42px, 0, 0); }
  100% {
    opacity: 0;
    -webkit-transform: scale(0.1) translate3d(2000px, 0, 0);
    transform: scale(0.1) translate3d(2000px, 0, 0);
    -webkit-transform-origin: right center;
    transform-origin: right center; } }
@keyframes zoomOutRight {
  40% {
    opacity: 1;
    -webkit-transform: scale3d(0.475, 0.475, 0.475) translate3d(-42px, 0, 0);
    transform: scale3d(0.475, 0.475, 0.475) translate3d(-42px, 0, 0); }
  100% {
    opacity: 0;
    -webkit-transform: scale(0.1) translate3d(2000px, 0, 0);
    transform: scale(0.1) translate3d(2000px, 0, 0);
    -webkit-transform-origin: right center;
    transform-origin: right center; } }
.zoomOutRight {
  -webkit-animation-name: zoomOutRight;
  animation-name: zoomOutRight; }

/**
* ZoomOutUp Keyframes Animation
*/
@-webkit-keyframes zoomOutUp {
  40% {
    opacity: 1;
    -webkit-transform: scale3d(0.475, 0.475, 0.475) translate3d(0, 60px, 0);
    transform: scale3d(0.475, 0.475, 0.475) translate3d(0, 60px, 0);
    -webkit-animation-timing-function: cubic-bezier(0.55, 0.055, 0.675, 0.19);
    animation-timing-function: cubic-bezier(0.55, 0.055, 0.675, 0.19); }
  100% {
    opacity: 0;
    -webkit-transform: scale3d(0.1, 0.1, 0.1) translate3d(0, -2000px, 0);
    transform: scale3d(0.1, 0.1, 0.1) translate3d(0, -2000px, 0);
    -webkit-transform-origin: center bottom;
    transform-origin: center bottom;
    -webkit-animation-timing-function: cubic-bezier(0.175, 0.885, 0.32, 1);
    animation-timing-function: cubic-bezier(0.175, 0.885, 0.32, 1); } }
@keyframes zoomOutUp {
  40% {
    opacity: 1;
    -webkit-transform: scale3d(0.475, 0.475, 0.475) translate3d(0, 60px, 0);
    transform: scale3d(0.475, 0.475, 0.475) translate3d(0, 60px, 0);
    -webkit-animation-timing-function: cubic-bezier(0.55, 0.055, 0.675, 0.19);
    animation-timing-function: cubic-bezier(0.55, 0.055, 0.675, 0.19); }
  100% {
    opacity: 0;
    -webkit-transform: scale3d(0.1, 0.1, 0.1) translate3d(0, -2000px, 0);
    transform: scale3d(0.1, 0.1, 0.1) translate3d(0, -2000px, 0);
    -webkit-transform-origin: center bottom;
    transform-origin: center bottom;
    -webkit-animation-timing-function: cubic-bezier(0.175, 0.885, 0.32, 1);
    animation-timing-function: cubic-bezier(0.175, 0.885, 0.32, 1); } }
.zoomOutUp {
  -webkit-animation-name: zoomOutUp;
  animation-name: zoomOutUp; }

/**
* SlideInDown Keyframes Animation
*/
@-webkit-keyframes slideInDown {
  0% {
    -webkit-transform: translate3d(0, -100%, 0);
    transform: translate3d(0, -100%, 0);
    visibility: visible; }
  100% {
    -webkit-transform: translate3d(0, 0, 0);
    transform: translate3d(0, 0, 0); } }
@keyframes slideInDown {
  0% {
    -webkit-transform: translate3d(0, -100%, 0);
    transform: translate3d(0, -100%, 0);
    visibility: visible; }
  100% {
    -webkit-transform: translate3d(0, 0, 0);
    transform: translate3d(0, 0, 0); } }
.slideInDown {
  -webkit-animation-name: slideInDown;
  animation-name: slideInDown; }

/**
* SlideInLeft Keyframes Animation
*/
@-webkit-keyframes slideInLeft {
  0% {
    -webkit-transform: translate3d(-100%, 0, 0);
    transform: translate3d(-100%, 0, 0);
    visibility: visible; }
  100% {
    -webkit-transform: translate3d(0, 0, 0);
    transform: translate3d(0, 0, 0); } }
@keyframes slideInLeft {
  0% {
    -webkit-transform: translate3d(-100%, 0, 0);
    transform: translate3d(-100%, 0, 0);
    visibility: visible; }
  100% {
    -webkit-transform: translate3d(0, 0, 0);
    transform: translate3d(0, 0, 0); } }
.slideInLeft {
  -webkit-animation-name: slideInLeft;
  animation-name: slideInLeft; }

/**
* SlideInRight Keyframes Animation
*/
@-webkit-keyframes slideInRight {
  0% {
    -webkit-transform: translate3d(100%, 0, 0);
    transform: translate3d(100%, 0, 0);
    visibility: visible; }
  100% {
    -webkit-transform: translate3d(0, 0, 0);
    transform: translate3d(0, 0, 0); } }
@keyframes slideInRight {
  0% {
    -webkit-transform: translate3d(100%, 0, 0);
    transform: translate3d(100%, 0, 0);
    visibility: visible; }
  100% {
    -webkit-transform: translate3d(0, 0, 0);
    transform: translate3d(0, 0, 0); } }
.slideInRight {
  -webkit-animation-name: slideInRight;
  animation-name: slideInRight; }

/**
* SlideInUp Keyframes Animation
*/
@-webkit-keyframes slideInUp {
  0% {
    -webkit-transform: translate3d(0, 100%, 0);
    transform: translate3d(0, 100%, 0);
    visibility: visible; }
  100% {
    -webkit-transform: translate3d(0, 0, 0);
    transform: translate3d(0, 0, 0); } }
@keyframes slideInUp {
  0% {
    -webkit-transform: translate3d(0, 100%, 0);
    transform: translate3d(0, 100%, 0);
    visibility: visible; }
  100% {
    -webkit-transform: translate3d(0, 0, 0);
    transform: translate3d(0, 0, 0); } }
.slideInUp {
  -webkit-animation-name: slideInUp;
  animation-name: slideInUp; }

/**
* SlideOutDown Keyframes Animation
*/
@-webkit-keyframes slideOutDown {
  0% {
    -webkit-transform: translate3d(0, 0, 0);
    transform: translate3d(0, 0, 0); }
  100% {
    visibility: hidden;
    -webkit-transform: translate3d(0, 100%, 0);
    transform: translate3d(0, 100%, 0); } }
@keyframes slideOutDown {
  0% {
    -webkit-transform: translate3d(0, 0, 0);
    transform: translate3d(0, 0, 0); }
  100% {
    visibility: hidden;
    -webkit-transform: translate3d(0, 100%, 0);
    transform: translate3d(0, 100%, 0); } }
.slideOutDown {
  -webkit-animation-name: slideOutDown;
  animation-name: slideOutDown; }

/**
* SlideOutLeft Keyframes Animation
*/
@-webkit-keyframes slideOutLeft {
  0% {
    -webkit-transform: translate3d(0, 0, 0);
    transform: translate3d(0, 0, 0); }
  100% {
    visibility: hidden;
    -webkit-transform: translate3d(-100%, 0, 0);
    transform: translate3d(-100%, 0, 0); } }
@keyframes slideOutLeft {
  0% {
    -webkit-transform: translate3d(0, 0, 0);
    transform: translate3d(0, 0, 0); }
  100% {
    visibility: hidden;
    -webkit-transform: translate3d(-100%, 0, 0);
    transform: translate3d(-100%, 0, 0); } }
.slideOutLeft {
  -webkit-animation-name: slideOutLeft;
  animation-name: slideOutLeft; }

/**
* SlideOutRight Keyframes Animation
*/
@-webkit-keyframes slideOutRight {
  0% {
    -webkit-transform: translate3d(0, 0, 0);
    transform: translate3d(0, 0, 0); }
  100% {
    visibility: hidden;
    -webkit-transform: translate3d(100%, 0, 0);
    transform: translate3d(100%, 0, 0); } }
@keyframes slideOutRight {
  0% {
    -webkit-transform: translate3d(0, 0, 0);
    transform: translate3d(0, 0, 0); }
  100% {
    visibility: hidden;
    -webkit-transform: translate3d(100%, 0, 0);
    transform: translate3d(100%, 0, 0); } }
.slideOutRight {
  -webkit-animation-name: slideOutRight;
  animation-name: slideOutRight; }

/**
* SlideOutUp Keyframes Animation
*/
@-webkit-keyframes slideOutUp {
  0% {
    -webkit-transform: translate3d(0, 0, 0);
    transform: translate3d(0, 0, 0); }
  100% {
    visibility: hidden;
    -webkit-transform: translate3d(0, -100%, 0);
    transform: translate3d(0, -100%, 0); } }
@keyframes slideOutUp {
  0% {
    -webkit-transform: translate3d(0, 0, 0);
    transform: translate3d(0, 0, 0); }
  100% {
    visibility: hidden;
    -webkit-transform: translate3d(0, -100%, 0);
    transform: translate3d(0, -100%, 0); } }
.slideOutUp {
  -webkit-animation-name: slideOutUp;
  animation-name: slideOutUp; }

/*
* @subsection   Typography
*/
h1, .heading-1 {
  font-size: 1.7rem;}
  @media (min-width: 992px) {
    h1, .heading-1 { } }

h2, .heading-2 {
  font-size: 1.4rem; }
  @media (min-width: 992px) {
    h2, .heading-2 {
      font-size: 1.65rem; } }

h3, .heading-3, .modal-popup .modal-title {
  /**font-size: 1.1rem;**/ }
  @media (min-width: 992px) {
    h3, .heading-3, .modal-popup .modal-title {
      /**font-size: 1.45rem;**/ } }

h4, .heading-4 {
  font-size: 1rem;
  font-weight: 600; }
  @media (min-width: 992px) {
    h4, .heading-4 {
      font-size: 1.2rem; } }

h5, .heading-5 {
  font-size: 1rem; }
  @media (min-width: 992px) {
    h5, .heading-5 {
      font-size: 1.1rem; } }

h6, .heading-6 {
  font-size: 1rem; }

h1,
.heading-1 {
  font-weight: 700;
  line-height: 1;
  margin: 0.5em 0;
  color: #292929; }

h2,
.heading-2 {
  font-weight: 700;
  line-height: 1;
  margin-bottom: 0.5em;
  letter-spacing: .02em;
  text-transform: uppercase;
  color: #292929; }

h3,
.heading-3,
.modal-popup .modal-title {
  font-weight: 700;
  line-height: 1;
  margin-bottom: 0.5em;
  color: #292929; }

h4,
.heading-4 {
  font-weight: 700;
  line-height: 1;
  margin-bottom: 0.5em;
  letter-spacing: .02em;
  color: #292929; }

h5,
.heading-5 {
  font-weight: 700;
  line-height: 1;
  margin-bottom: 0.5em;
  letter-spacing: .02em;
  text-transform: uppercase;
  color: #292929; }

h6,
.heading-6 {
  font-weight: 700;
  line-height: 1;
  margin-bottom: 0.5em;
  letter-spacing: .02em;
  text-transform: uppercase;
  color: #292929; }

.page-title,
.section-title {
  text-align: center; }

.text-center {
  text-align: center; }


  a:hover {
    transition: 0.3s ease; }

p {
  margin-bottom: 1rem; }

p a,
.list a,
.contact-info a {
  color: #00afec; }
  .list a:hover,
  .contact-info a:hover, .block-content a:hover {color: #00afec; text-decoration: underline; }

mark {
  color: #fff;
  background: #dd2b35; }

small {
  font-size: .8em; }

pre {
  white-space: normal; }

dl dt {
  font-weight: 700; }
dl dd {
  padding-left: 1.5rem; }


  .mj-specs {
    overflow: hidden;
    _zoom: 1;
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
    -moz-font-feature-settings: "liga","kern";
    width: 1200px;
    margin: 0 auto;
    padding: 40px 0;
}
.mj-specs .specs-items {
    overflow: hidden;
    _zoom: 1;
    list-style: none;
    border-bottom: 1px solid #e9e9e9;
    border-top: 1px solid #e9e9e9;
}
.mj-specs .specs-items .items-title {
    position: absolute;
    top: 0;
    left: 0;
    width: 300px;
    height: 100%;
    text-align: center;
    border-right: 1px solid #e9e9e9;
}
.mj-specs .specs-items .items-title span {
    font-size: 20px;
    position: absolute;
    top: 50%;
    left: 0;
    width: 100%;
    margin-top: -20px;
    color: #000;
}
.mj-specs .specs-items .items-content .items-text {
    font-size: 14px;text-align: left;
    padding: 40px 0 40px 96px;
}

.mj-specs .specs-items .items-content .items-text p b {
    font-weight: normal;
    float: left;
    /**width: 230px;180px**/
    margin-left: -180px;
    line-height: 35px;font-size: 14px;
}
.mj-specs .specs-items .items-content .items-text p span {
    line-height: 30px;font-size: 14px;
    color: #333;display: block;
    margin: 0 0 0 150px;
} 
.mj-specs .specs-items .items-content .items-text p.ahead {
    padding-left: 0;
}
.phone-specs-items{border-top: 1px solid #eee;}
#phone_specification .items-title{padding: 10px 0;}
.items-text-title{font-size:14px;}
.items-text-info{font-size: 12px;color: #999;padding: 0 0 10px;}

.mj-specs .specs-items .items-content {
    position: relative;
    padding-left: 300px;
    color: #888;
} 
.mj-specs .specs-items .items-content .items-text p {
  /*  margin: 1em 0 0; */
    padding-left: 280px;
    min-height: 35px;
}
.csslider1, .csslider2{
display: inline-block;
position: relative;
max-width: 833px;
width: 100%;
margin-top: 10px;
}
.csslider1 > .cs_anchor, .csslider2 > .cs_anchor {
display: none;
}
.csslider1 > ul, .csslider2 > ul {
position: relative;
z-index: 1;
font-size: 0;
line-height: 0;
margin: 0 auto;
padding: 0;
overflow: hidden;
white-space: nowrap;
}
.csslider1 > ul > li.img img, .csslider2 > ul > li.img img {
width: 100%;
}
.csslider1 > ul > li.img, .csslider2 > ul > li.img  {
font-size: 0pt;

-khtml-user-select: none;
-moz-user-select: none;
user-select: none;
}
.csslider1 > ul > li, .csslider2 > ul > li {
position: relative;
display: inline-block;
width: 100%;
height: 100%;
overflow: hidden;
font-size: 15px;
font-size: initial;
line-height: normal;
white-space: normal;
vertical-align: top;
-webkit-box-sizing: border-box;
-moz-box-sizing: border-box;
box-sizing: border-box;

-webkit-transform: translate3d(0,0,0);
-moz-transform: translate3d(0,0,0);
-ms-transform: translate3d(0,0,0);
-o-transform: translate3d(0,0,0);
transform: translate3d(0,0,0);
}
.csslider1 .cs_lnk, .csslider2 .cs_lnk{
position: absolute;
top: -9999px;
left: -9999px;
font-size: 0pt;
opacity: 0;
filter: alpha(opacity=0);
}
.csslider1 > .cs_arrowprev,
.csslider1 > .cs_arrownext,
.csslider2 > .cs_arrowprev,
.csslider2 > .cs_arrownext {
position: absolute;
top: 50%;
-webkit-box-sizing: content-box;
-moz-box-sizing: content-box;
box-sizing: content-box;

-webkit-touch-callout: none;
-webkit-user-select: none;
-khtml-user-select: none;
-moz-user-select: none;
-ms-user-select: none;
user-select: none;
z-index: 5;
}
.csslider1 > .cs_arrowprev > label,
.csslider1 > .cs_arrownext > label,
.csslider2 > .cs_arrowprev > label,
.csslider2 > .cs_arrownext > label {
position: absolute;

text-decoration: none;
cursor: pointer;
opacity: 0;
z-index: -1;
}
.csslider1 > .cs_arrowprev, .csslider2 > .cs_arrowprev {
left: 0;
}
.csslider1 > .cs_arrownext, .csslider2 > .cs_arrownext {
right: 0;
}

.csslider1 > .cs_arrowprev > label.num2,
.csslider1 > .cs_arrownext > label.num1,
.csslider2 > .cs_arrowprev > label.num12,
.csslider2 > .cs_arrownext > label.num11  {
opacity: 1;
z-index: 5;
}
.csslider1 > .slide:checked ~ .cs_arrowprev > label,
.csslider1 > .slide:checked ~ .cs_arrownext > label,
.csslider2 > .slide:checked ~ .cs_arrowprev > label,
.csslider2 > .slide:checked ~ .cs_arrownext > label  {
opacity: 0;
z-index: -1;
}



.csslider1 > #cs_slide1_0:checked ~ .cs_arrowprev > label.num2,
.csslider1 > #cs_slide1_0:checked ~ .cs_arrownext > label.num1, 
.csslider1 > #cs_slide1_1:checked ~ .cs_arrowprev > label.num0,
.csslider1 > #cs_slide1_1:checked ~ .cs_arrownext > label.num2, 
.csslider1 > #cs_slide1_2:checked ~ .cs_arrowprev > label.num1,
.csslider1 > #cs_slide1_2:checked ~ .cs_arrownext > label.num0,
.csslider2 > #cs_slide1_10:checked ~ .cs_arrowprev > label.num12,
.csslider2 > #cs_slide1_10:checked ~ .cs_arrownext > label.num11, 
.csslider2 > #cs_slide1_11:checked ~ .cs_arrowprev > label.num10,
.csslider2 > #cs_slide1_11:checked ~ .cs_arrownext > label.num12, 
.csslider2 > #cs_slide1_12:checked ~ .cs_arrowprev > label.num11,
.csslider2 > #cs_slide1_12:checked ~ .cs_arrownext > label.num10  {
opacity: 1;
z-index: 5;
}

/* calculate autoplay */
@-webkit-keyframes arrow {
0%, 33.32333333333334% { opacity: 1; z-index: 5; }
33.333333333333336%, 100%	{ opacity: 0; z-index: -1; }
}
@-moz-keyframes arrow {
0%, 33.32333333333334% { opacity: 1; z-index: 5; }
33.333333333333336%, 100%	{ opacity: 0; z-index: -1; }
}
@-ms-keyframes arrow {
0%, 33.32333333333334% { opacity: 1; z-index: 5; }
33.333333333333336%, 100%	{ opacity: 0; z-index: -1; }
}
@-o-keyframes arrow {
0%, 33.32333333333334% { opacity: 1; z-index: 5; }
33.333333333333336%, 100%	{ opacity: 0; z-index: -1; }
}
@keyframes arrow {
0%, 33.32333333333334% { opacity: 1; z-index: 5; }
33.333333333333336%, 100%	{ opacity: 0; z-index: -1; }
}


.csslider1 > #cs_play1:checked ~ .cs_arrowprev > label.num2,
.csslider1 > #cs_play1:checked ~ .cs_arrownext > label.num1,
.csslider1 > #cs_pause1:checked ~ .cs_arrowprev > label.num2,
.csslider1 > #cs_pause1:checked ~ .cs_arrownext > label.num1,
.csslider2 > #cs_play1:checked ~ .cs_arrowprev > label.num12,
.csslider2 > #cs_play1:checked ~ .cs_arrownext > label.num11,
.csslider2 > #cs_pause1:checked ~ .cs_arrowprev > label.num12,
.csslider2 > #cs_pause1:checked ~ .cs_arrownext > label.num11 {
-webkit-animation: arrow 12000ms infinite -2000ms;
-moz-animation: arrow 12000ms infinite -2000ms;
-ms-animation: arrow 12000ms infinite -2000ms;
-o-animation: arrow 12000ms infinite -2000ms;
animation: arrow 12000ms infinite -2000ms;

}
.csslider1 > #cs_play1:checked ~ .cs_arrowprev > label.num0,
.csslider1 > #cs_play1:checked ~ .cs_arrownext > label.num2,
.csslider1 > #cs_pause1:checked ~ .cs_arrowprev > label.num0,
.csslider1 > #cs_pause1:checked ~ .cs_arrownext > label.num2,
.csslider2 > #cs_play1:checked ~ .cs_arrowprev > label.num10,
.csslider2 > #cs_play1:checked ~ .cs_arrownext > label.num12,
.csslider2 > #cs_pause1:checked ~ .cs_arrowprev > label.num10,
.csslider2 > #cs_pause1:checked ~ .cs_arrownext > label.num12 {
-webkit-animation: arrow 12000ms infinite 2000ms;
-moz-animation: arrow 12000ms infinite 2000ms;
-ms-animation: arrow 12000ms infinite 2000ms;
-o-animation: arrow 12000ms infinite 2000ms;
animation: arrow 12000ms infinite 2000ms;

}
.csslider1 > #cs_play1:checked ~ .cs_arrowprev > label.num1,
.csslider1 > #cs_play1:checked ~ .cs_arrownext > label.num0,
.csslider1 > #cs_pause1:checked ~ .cs_arrowprev > label.num1,
.csslider1 > #cs_pause1:checked ~ .cs_arrownext > label.num0,
.csslider2 > #cs_play1:checked ~ .cs_arrowprev > label.num11,
.csslider2 > #cs_play1:checked ~ .cs_arrownext > label.num10,
.csslider2 > #cs_pause1:checked ~ .cs_arrowprev > label.num11,
.csslider2 > #cs_pause1:checked ~ .cs_arrownext > label.num10 {
-webkit-animation: arrow 12000ms infinite 6000ms;
-moz-animation: arrow 12000ms infinite 6000ms;
-ms-animation: arrow 12000ms infinite 6000ms;
-o-animation: arrow 12000ms infinite 6000ms;
animation: arrow 12000ms infinite 6000ms;

}


.csslider1.cs_pauseHover:hover > .cs_arrowprev > label,
.csslider1 > #cs_pause1:checked ~ .cs_arrowprev > label,
.csslider1.cs_pauseHover:hover > .cs_arrownext > label,
.csslider1 > #cs_pause1:checked ~ .cs_arrownext > label,
.csslider2.cs_pauseHover:hover > .cs_arrowprev > label,
.csslider2 > #cs_pause1:checked ~ .cs_arrowprev > label,
.csslider2.cs_pauseHover:hover > .cs_arrownext > label,
.csslider2 > #cs_pause1:checked ~ .cs_arrownext > label{
-webkit-animation-play-state: paused !important;
-moz-animation-play-state: paused !important;
-ms-animation-play-state: paused !important;
-o-animation-play-state: paused !important;
animation-play-state: paused !important;   
}

/* stop */
.csslider1 > .slide:checked ~ .cs_arrowprev > label,
.csslider1 > .slide:checked ~ .cs_arrownext > label,
.csslider2 > .slide:checked ~ .cs_arrowprev > label,
.csslider2 > .slide:checked ~ .cs_arrownext > label {
-webkit-animation: none;
-moz-animation: none;
-ms-animation: none;
-o-animation: none;
animation: none;
}


/* /calculate autoplay */
.csslider1 > .cs_bullets, .csslider2 > .cs_bullets {
position: absolute;
left: 0;
width: 100%;
z-index: 6;
font-size: 0;
line-height: 8pt;
text-align: center;
-webkit-touch-callout: none;
-webkit-user-select: none;
-khtml-user-select: none;
-moz-user-select: none;
-ms-user-select: none;
user-select: none;
}
.csslider1 > .cs_bullets > div, .csslider2 > .cs_bullets > div {
margin-left: -50%;
width: 100%;
}
.csslider1 > .cs_bullets > label, .csslider2 > .cs_bullets > label {
position: relative;
display: inline-block;
cursor: pointer;
} 
.csslider1 > #cs_slide1_0:checked ~ ul > li.num0,
.csslider1 > #cs_slide1_1:checked ~ ul > li.num1,
.csslider1 > #cs_slide1_2:checked ~ ul > li.num2,
.csslider2 > #cs_slide1_10:checked ~ ul > li.num10,
.csslider2 > #cs_slide1_11:checked ~ ul > li.num11,
.csslider2 > #cs_slide1_12:checked ~ ul > li.num12 {
opacity: 1;
z-index: 2;
}

.csslider1 > ul > li, .csslider2 > ul > li {
position: absolute;
left: 0;
top: 0;
display: inline-block;
opacity: 0;
z-index: 1;

  -webkit-transition: opacity 2000ms ease;
  -moz-transition: opacity 2000ms ease;
  -ms-transition: opacity 2000ms ease;
  -o-transition: opacity 2000ms ease;
  transition: opacity 2000ms ease;
  
}
.csslider1 > ul > li.num0, .csslider2 > ul > li.num10 {
opacity: 1;
z-index: 2;
}
.csslider1 > .slide:checked ~ ul > li.num0, .csslider2 > .slide:checked ~ ul > li.num10  {
opacity: 0;
z-index: 1;
}

/* calculate autoplay */
@-webkit-keyframes fade {
0%, 50%, 100%	{ opacity: 0; z-index: 2; }
16.666666666666668%, 33.333333333333336%	{ opacity: 1; z-index: 2; }
}
@-moz-keyframes fade {
0%, 50%, 100%	{ opacity: 0; z-index: 2; }
16.666666666666668%, 33.333333333333336%	{ opacity: 1; z-index: 2; }
}
@-ms-keyframes fade {
0%, 50%, 100%	{ opacity: 0; z-index: 2; }
16.666666666666668%, 33.333333333333336%	{ opacity: 1; z-index: 2; }
}
@-o-keyframes fade {
0%, 50%, 100%	{ opacity: 0; z-index: 2; }
16.666666666666668%, 33.333333333333336%	{ opacity: 1; z-index: 2; }
}
@keyframes fade {
0%, 50%, 100%	{ opacity: 0; z-index: 2; }
16.666666666666668%, 33.333333333333336%	{ opacity: 1; z-index: 2; }
}


.csslider1 > #cs_play1:checked ~ ul > li.num0,
.csslider1 > #cs_pause1:checked ~ ul > li.num0,
.csslider2 > #cs_play1:checked ~ ul > li.num10,
.csslider2 > #cs_pause1:checked ~ ul > li.num10 {
-webkit-animation: fade 12000ms infinite -2000ms;
-moz-animation: fade 12000ms infinite -2000ms;
-ms-animation: fade 12000ms infinite -2000ms;
-o-animation: fade 12000ms infinite -2000ms;
animation: fade 12000ms infinite -2000ms;

}
.csslider1 > #cs_play1:checked ~ ul > li.num1,
.csslider1 > #cs_pause1:checked ~ ul > li.num1,
.csslider2 > #cs_play1:checked ~ ul > li.num11,
.csslider2 > #cs_pause1:checked ~ ul > li.num11 {
-webkit-animation: fade 12000ms infinite 2000ms;
-moz-animation: fade 12000ms infinite 2000ms;
-ms-animation: fade 12000ms infinite 2000ms;
-o-animation: fade 12000ms infinite 2000ms;
animation: fade 12000ms infinite 2000ms;

}
.csslider1 > #cs_play1:checked ~ ul > li.num2,
.csslider1 > #cs_pause1:checked ~ ul > li.num2,
.csslider2 > #cs_play1:checked ~ ul > li.num12,
.csslider2 > #cs_pause1:checked ~ ul > li.num12 {
-webkit-animation: fade 12000ms infinite 6000ms;
-moz-animation: fade 12000ms infinite 6000ms;
-ms-animation: fade 12000ms infinite 6000ms;
-o-animation: fade 12000ms infinite 6000ms;
animation: fade 12000ms infinite 6000ms;

}




.csslider1 > #cs_play1:checked ~ ul > li,
.csslider1 > #cs_pause1:checked ~ ul > li,
.csslider2 > #cs_play1:checked ~ ul > li,
.csslider2 > #cs_pause1:checked ~ ul > li {
-webkit-transition: none;
-moz-transition: none;
-ms-transition: none;
-o-transition: none;
transition: none;

}

.csslider1.cs_pauseHover:hover > ul > li,
.csslider1 > #cs_pause1:checked ~ ul > li,
.csslider2.cs_pauseHover:hover > ul > li,
.csslider2 > #cs_pause1:checked ~ ul > li{
-webkit-animation-play-state: paused !important;
-moz-animation-play-state: paused !important;
-ms-animation-play-state: paused !important;
-o-animation-play-state: paused !important;
animation-play-state: paused !important;
}
/* stop */

.csslider1 > .slide:checked ~ ul > li, .csslider2 > .slide:checked ~ ul > li {
-webkit-animation: none;
-moz-animation: none;
-ms-animation: none;
-o-animation: none;
animation: none;
}

/* /calculate autoplay */
.csslider1, .csslider2 {
-webkit-perspective: 500px;
-moz-perspective: 500px;
-ms-perspective: 500px;
-o-perspective: 500px;
perspective: 500px;

}
.csslider1 > .cs_play_pause, .csslider2 > .cs_play_pause {
  -webkit-transition: .5s opacity 0s ease;
  -moz-transition: .5s opacity 0s ease;
  -ms-transition: .5s opacity 0s ease;
  -o-transition: .5s opacity 0s ease;
  transition: .5s opacity 0s ease;
  
}
.csslider1 > .cs_arrowprev, .csslider2 > .cs_arrowprev {
  -webkit-transition: .5s opacity .15s ease, .5s -webkit-transform .15s cubic-bezier(0.680, -0.550, 0.265, 1.550);
  -moz-transition: .5s opacity .15s ease, .5s -moz-transform .15s cubic-bezier(0.680, -0.550, 0.265, 1.550);
  -ms-transition: .5s opacity .15s ease, .5s -ms-transform .15s cubic-bezier(0.680, -0.550, 0.265, 1.550);
  -o-transition: .5s opacity .15s ease, .5s -o-transform .15s cubic-bezier(0.680, -0.550, 0.265, 1.550);
  transition: .5s opacity .15s ease, .5s transform .15s cubic-bezier(0.680, -0.550, 0.265, 1.550);
  
-webkit-transform: rotateY(-90deg);
-moz-transform: rotateY(-90deg);
-ms-transform: rotateY(-90deg);
-o-transform: rotateY(-90deg);
transform: rotateY(-90deg);

}
.csslider1 > .cs_arrownext, .csslider2 > .cs_arrownext {
  -webkit-transition: .5s opacity .3s ease, .5s -webkit-transform .3s cubic-bezier(0.680, -0.550, 0.265, 1.550);
  -moz-transition: .5s opacity .3s ease, .5s -moz-transform .3s cubic-bezier(0.680, -0.550, 0.265, 1.550);
  -ms-transition: .5s opacity .3s ease, .5s -ms-transform .3s cubic-bezier(0.680, -0.550, 0.265, 1.550);
  -o-transition: .5s opacity .3s ease, .5s -o-transform .3s cubic-bezier(0.680, -0.550, 0.265, 1.550);
  transition: .5s opacity .3s ease, .5s transform .3s cubic-bezier(0.680, -0.550, 0.265, 1.550);
  
-webkit-transform: rotateY(90deg);
-moz-transform: rotateY(90deg);
-ms-transform: rotateY(90deg);
-o-transform: rotateY(90deg);
transform: rotateY(90deg);

}
.csslider1 > .cs_arrowprev,
.csslider1 > .cs_arrownext,
.csslider1 > .cs_play_pause,
.csslider2 > .cs_arrowprev,
.csslider2 > .cs_arrownext,
.csslider2 > .cs_play_pause {
opacity: 1;
}
.csslider1:hover > .cs_arrowprev,
.csslider1:hover > .cs_arrownext,
.csslider1:hover > .cs_play_pause,
.csslider2:hover > .cs_arrowprev,
.csslider2:hover > .cs_arrownext,
.csslider2:hover > .cs_play_pause {
opacity: 1;

}
.csslider1 > .cs_arrowprev > label, .csslider2 > .cs_arrowprev > label{
overflow: hidden;
margin-top: -35px;
width: 15px;
height: 26px;
background:url('/instar/images/Arrow-right-gray.png') no-repeat; 
}
.csslider1 > .cs_arrownext > label, .csslider2 > .cs_arrownext > label {
overflow: hidden;
margin-top: -35px;
width: 15px;
height: 26px;
background:url('/instar/images/Arrow-left-gray.png') no-repeat; 
}
.csslider1 > .cs_arrowprev > label:hover, .csslider2 > .cs_arrowprev > label:hover{
overflow: hidden;
margin-top: -35px;
width: 15px;
height: 26px;
background:url('/instar/images/Arrow-right-blue.png') no-repeat; 
}
.csslider1 > .cs_arrownext > label:hover, .csslider2 > .cs_arrownext > label:hover{
overflow: hidden;
margin-top: -35px;
width: 15px;
height: 26px;
background:url('/instar/images/Arrow-left-blue.png') no-repeat; 
}
.csslider1 > .cs_arrowprev, .csslider2 > .cs_arrowprev {
left: 10px;
}
.csslider1 > .cs_arrownext, .csslider2 > .cs_arrownext {
right: 10px;
}
.csslider1 > .cs_arrowprev > label, .csslider2 > .cs_arrowprev > label {
right: 0;
}
.csslider1 > .cs_arrownext > label, .csslider2 > .cs_arrownext > label {
left: 0;
} 



.csslider1 > .cs_arrowprev > label,
.csslider1 > .cs_arrownext > label,
.csslider2 > .cs_arrowprev > label,
.csslider2> .cs_arrownext > label {
-webkit-transition: 300ms width ease, 300ms margin-left ease, 300ms background-color ease;
-moz-transition: 300ms width ease, 300ms margin-left ease, 300ms background-color ease;
-ms-transition: 300ms width ease, 300ms margin-left ease, 300ms background-color ease;
-o-transition: 300ms width ease, 300ms margin-left ease, 300ms background-color ease;
transition: 300ms width ease, 300ms margin-left ease, 300ms background-color ease;

}
.csslider1 > .cs_bullets, .csslider2 > .cs_bullets {
bottom: 5px;
margin-bottom: 5px;
}

.csslider1 > .cs_bullets > label, .csslider2 > .cs_bullets > label {
-webkit-perspective: 500px;
-moz-perspective: 500px;
-ms-perspective: 500px;
-o-perspective: 500px;
perspective: 500px;

}

.csslider1 > .cs_bullets > label, .csslider2 > .cs_bullets > label {
margin: 0 6px;
padding: 5px;
-webkit-border-radius: 50%;
-moz-border-radius: 50%;
border-radius: 50%;

/* Fallback for web browsers that doesn't support RGBa */
background: #000;
background-color: rgba(0,0,0,0.6);
}

.csslider1 > .cs_bullets > label.num0, .csslider2 > .cs_bullets > label.num10 {
background-color: #00afec;
}
.csslider1 > .slide:checked ~ .cs_bullets > label, .csslider2 > .slide:checked ~ .cs_bullets > label {
/* Fallback for web browsers that doesn't support RGBa */
background: #000;
background-color: rgba(0,0,0,0.6);
}

.csslider1 > #cs_slide1_0:checked ~ .cs_bullets > label.num0,
.csslider1 > #cs_slide1_1:checked ~ .cs_bullets > label.num1,
.csslider1 > #cs_slide1_2:checked ~ .cs_bullets > label.num2,
.csslider2 > #cs_slide1_10:checked ~ .cs_bullets > label.num10,
.csslider2 > #cs_slide1_11:checked ~ .cs_bullets > label.num11,
.csslider2 > #cs_slide1_12:checked ~ .cs_bullets > label.num12 {
background-color: #00afec;
}

.csslider1 > .cs_bullets > label:hover, .csslider2 > .cs_bullets > label:hover {
background-color: #00afec;
}

/* calculate autoplay */
@-webkit-keyframes bullet {
0%, 33.32333333333334%	{ background-color: #00afec; }
33.333333333333336%, 100% { background: #000; background-color: rgba(0,0,0,0.6); }
}
@-moz-keyframes bullet {
0%, 33.32333333333334%	{ background-color: #00afec; }
33.333333333333336%, 100% { background: #000; background-color: rgba(0,0,0,0.6); }
}
@-ms-keyframes bullet {
0%, 33.32333333333334%	{ background-color: #00afec; }
33.333333333333336%, 100% { background: #000; background-color: rgba(0,0,0,0.6); }
}
@-o-keyframes bullet {
0%, 33.32333333333334%	{ background-color: #00afec; }
33.333333333333336%, 100% { background: #000; background-color: rgba(0,0,0,0.6); }
}
@keyframes bullet {
0%, 33.32333333333334%	{ background-color: #00afec; }
33.333333333333336%, 100% { background: #000; background-color: rgba(0,0,0,0.6); }
}


.csslider1 > #cs_play1:checked ~ .cs_bullets > label.num0,
.csslider1 > #cs_pause1:checked ~ .cs_bullets > label.num0,
.csslider2 > #cs_play1:checked ~ .cs_bullets > label.num0,
.csslider2 > #cs_pause1:checked ~ .cs_bullets > label.num0  {
-webkit-animation: bullet 12000ms infinite -2000ms;
-moz-animation: bullet 12000ms infinite -2000ms;
-ms-animation: bullet 12000ms infinite -2000ms;
-o-animation: bullet 12000ms infinite -2000ms;
animation: bullet 12000ms infinite -2000ms;

}
.csslider1 > #cs_play1:checked ~ .cs_bullets > label.num1,
.csslider1 > #cs_pause1:checked ~ .cs_bullets > label.num1,
.csslider2 > #cs_play1:checked ~ .cs_bullets > label.num11,
.csslider2 > #cs_pause1:checked ~ .cs_bullets > label.num11 {
-webkit-animation: bullet 12000ms infinite 2000ms;
-moz-animation: bullet 12000ms infinite 2000ms;
-ms-animation: bullet 12000ms infinite 2000ms;
-o-animation: bullet 12000ms infinite 2000ms;
animation: bullet 12000ms infinite 2000ms;

}
.csslider1 > #cs_play1:checked ~ .cs_bullets > label.num2,
.csslider1 > #cs_pause1:checked ~ .cs_bullets > label.num2,
.csslider2 > #cs_play1:checked ~ .cs_bullets > label.num12,
.csslider2 > #cs_pause1:checked ~ .cs_bullets > label.num12 {
-webkit-animation: bullet 12000ms infinite 6000ms;
-moz-animation: bullet 12000ms infinite 6000ms;
-ms-animation: bullet 12000ms infinite 6000ms;
-o-animation: bullet 12000ms infinite 6000ms;
animation: bullet 12000ms infinite 6000ms;

}




.csslider1 > #cs_play1:checked ~ .cs_bullets > label,
.csslider1 > #cs_pause1:checked ~ .cs_bullets > label,
.csslider2 > #cs_play1:checked ~ .cs_bullets > label,
.csslider2 > #cs_pause1:checked ~ .cs_bullets > label {
  -webkit-transition: none;
  -moz-transition: none;
  -ms-transition: none;
  -o-transition: none;
  transition: none;
  
}

.csslider1.cs_pauseHover:hover > .cs_bullets > label,
.csslider1 > #cs_pause1:checked ~ .cs_bullets > label,
.csslider2.cs_pauseHover:hover > .cs_bullets > label,
.csslider2 > #cs_pause1:checked ~ .cs_bullets > label {
-webkit-animation-play-state: paused !important;
-moz-animation-play-state: paused !important;
-ms-animation-play-state: paused !important;
-o-animation-play-state: paused !important;
animation-play-state: paused !important;
}

/* stop */

.csslider1 > .slide:checked ~ .cs_bullets > label, .csslider2 > .slide:checked ~ .cs_bullets > label {
-webkit-animation: none;
-moz-animation: none;
-ms-animation: none;
-o-animation: none;
animation: none;
}

/* /calculate autoplay */

 


/* calculate autoplay */
@-webkit-keyframes cs_descrWrapper {
3.0625%, 37.708333333333336%	{ z-index: 2; }
37.718333333333334%, 100%	{ z-index: 0; }
}
@-moz-keyframes cs_descrWrapper {
3.0625%, 37.708333333333336%	{ z-index: 2; }
37.718333333333334%, 100%	{ z-index: 0; }
}
@-ms-keyframes cs_descrWrapper {
3.0625%, 37.708333333333336%	{ z-index: 2; }
37.718333333333334%, 100%	{ z-index: 0; }
}
@-o-keyframes cs_descrWrapper {
3.0625%, 37.708333333333336%	{ z-index: 2; }
37.718333333333334%, 100%	{ z-index: 0; }
}
@keyframes cs_descrWrapper {
3.0625%, 37.708333333333336%	{ z-index: 2; }
37.718333333333334%, 100%	{ z-index: 0; }
}

 


@-webkit-keyframes cs_title {
3.0625%, 30.260833333333334%	{ opacity: 1; -webkit-transform: rotateX(-9deg); z-index: 2; visibility: visible;}
4.375%, 28.948333333333334%	{ opacity: 1; -webkit-transform: rotateX(0deg); z-index: 2; visibility: visible;}
33.333333333333336%	{ opacity: 0; -webkit-transform: rotateX(90deg); z-index: 2; visibility: hidden;}
33.343333333333334%, 100%	{ z-index: 0; }
}
@-moz-keyframes cs_title {
3.0625%, 30.260833333333334%	{ opacity: 1; -moz-transform: rotateX(-9deg); z-index: 2; visibility: visible;}
4.375%, 28.948333333333334%	{ opacity: 1; -moz-transform: rotateX(0deg); z-index: 2; visibility: visible;}
33.333333333333336%	{ opacity: 0; -moz-transform: rotateX(90deg); z-index: 2; visibility: hidden;}
33.343333333333334%, 100%	{ z-index: 0; }
}
@-ms-keyframes cs_title {
3.0625%, 30.260833333333334%	{ opacity: 1; -ms-transform: rotateX(-9deg); z-index: 2; visibility: visible;}
4.375%, 28.948333333333334%	{ opacity: 1; -ms-transform: rotateX(0deg); z-index: 2; visibility: visible;}
33.333333333333336%	{ opacity: 0; -ms-transform: rotateX(90deg); z-index: 2; visibility: hidden;}
33.343333333333334%, 100%	{ z-index: 0; }
}
@-o-keyframes cs_title {
3.0625%, 30.260833333333334%	{ opacity: 1; -o-transform: rotateX(-9deg); z-index: 2; visibility: visible;}
4.375%, 28.948333333333334%	{ opacity: 1; -o-transform: rotateX(0deg); z-index: 2; visibility: visible;}
33.333333333333336%	{ opacity: 0; -o-transform: rotateX(90deg); z-index: 2; visibility: hidden;}
33.343333333333334%, 100%	{ z-index: 0; }
}
@keyframes cs_title {
3.0625%, 30.260833333333334%	{ opacity: 1; transform: rotateX(-9deg); z-index: 2; visibility: visible;}
4.375%, 28.948333333333334%	{ opacity: 1; transform: rotateX(0deg); z-index: 2; visibility: visible;}
33.333333333333336%	{ opacity: 0; transform: rotateX(90deg); z-index: 2; visibility: hidden;}
33.343333333333334%, 100%	{ z-index: 0; }
}



@-webkit-keyframes cs_descr {
6.125%, 25.885833333333334%	{ opacity: 1; -webkit-transform: rotateX(9deg); z-index: 1; visibility: visible;}
8.75%, 24.573333333333334%	{ opacity: 1; -webkit-transform: rotateX(0deg); z-index: 1; visibility: visible;}
33.333333333333336%	{ opacity: 0; -webkit-transform: rotateX(-90deg); z-index: 1; visibility: hidden;}
33.343333333333334%, 100%	{ z-index: 0; }
}
@-moz-keyframes cs_descr {
6.125%, 25.885833333333334%	{ opacity: 1; -moz-transform: rotateX(9deg); z-index: 1; visibility: visible;}
8.75%, 24.573333333333334%	{ opacity: 1; -moz-transform: rotateX(0deg); z-index: 1; visibility: visible;}
33.333333333333336%	{ opacity: 0; -moz-transform: rotateX(-90deg); z-index: 1; visibility: hidden;}
33.343333333333334%, 100%	{ z-index: 0; }
}
@-ms-keyframes cs_descr {
6.125%, 25.885833333333334%	{ opacity: 1; -ms-transform: rotateX(9deg); z-index: 1; visibility: visible;}
8.75%, 24.573333333333334%	{ opacity: 1; -ms-transform: rotateX(0deg); z-index: 1; visibility: visible;}
33.333333333333336%	{ opacity: 0; -ms-transform: rotateX(-90deg); z-index: 1; visibility: hidden;}
33.343333333333334%, 100%	{ z-index: 0; }
}
@-o-keyframes cs_descr {
6.125%, 25.885833333333334%	{ opacity: 1; -o-transform: rotateX(9deg); z-index: 1; visibility: visible;}
8.75%, 24.573333333333334%	{ opacity: 1; -o-transform: rotateX(0deg); z-index: 1; visibility: visible;}
33.333333333333336%	{ opacity: 0; -o-transform: rotateX(-90deg); z-index: 1; visibility: hidden;}
33.343333333333334%, 100%	{ z-index: 0; }
}
@keyframes cs_descr {
6.125%, 25.885833333333334%	{ opacity: 1; transform: rotateX(9deg); z-index: 1; visibility: visible;}
8.75%, 24.573333333333334%	{ opacity: 1; transform: rotateX(0deg); z-index: 1; visibility: visible;}
33.333333333333336%	{ opacity: 0; transform: rotateX(-90deg); z-index: 1; visibility: hidden;}
33.343333333333334%, 100%	{ z-index: 0; }
}

 

@-webkit-keyframes cs_title_text {
3.0625%, 30.260833333333334%	{ opacity: 1; -webkit-transform: translateX(-1%); }
4.375%, 28.948333333333334%	{ opacity: 1; -webkit-transform: translateX(0%); }
33.333333333333336%	{ opacity: 0; -webkit-transform: translateX(100%); }
}
@-moz-keyframes cs_title_text {
3.0625%, 30.260833333333334%	{ opacity: 1; -moz-transform: translateX(-1%); }
4.375%, 28.948333333333334%	{ opacity: 1; -moz-transform: translateX(0%); }
33.333333333333336%	{ opacity: 0; -moz-transform: translateX(100%); }
}
@-ms-keyframes cs_title_text {
3.0625%, 30.260833333333334%	{ opacity: 1; -ms-transform: translateX(-1%); }
4.375%, 28.948333333333334%	{ opacity: 1; -ms-transform: translateX(0%); }
33.333333333333336%	{ opacity: 0; -ms-transform: translateX(100%); }
}
@-o-keyframes cs_title_text {
3.0625%, 30.260833333333334%	{ opacity: 1; -o-transform: translateX(-1%); }
4.375%, 28.948333333333334%	{ opacity: 1; -o-transform: translateX(0%); }
33.333333333333336%	{ opacity: 0; -o-transform: translateX(100%); }
}
@keyframes cs_title_text {
3.0625%, 30.260833333333334%	{ opacity: 1; transform: translateX(-1%); }
4.375%, 28.948333333333334%	{ opacity: 1; transform: translateX(0%); }
33.333333333333336%	{ opacity: 0; transform: translateX(100%); }
}


@-webkit-keyframes cs_descr_text {
6.125%, 25.885833333333334%	{ opacity: 1; -webkit-transform: translateX(1%); }
8.75%, 24.573333333333334%	{ opacity: 1; -webkit-transform: translateX(0%); }
33.333333333333336%	{ opacity: 0; -webkit-transform: translateX(-100%); }
}
@-moz-keyframes cs_descr_text {
6.125%, 25.885833333333334%	{ opacity: 1; -moz-transform: translateX(1%); }
8.75%, 24.573333333333334%	{ opacity: 1; -moz-transform: translateX(0%); }
33.333333333333336%	{ opacity: 0; -moz-transform: translateX(-100%); }
}
@-ms-keyframes cs_descr_text {
6.125%, 25.885833333333334%	{ opacity: 1; -ms-transform: translateX(1%); }
8.75%, 24.573333333333334%	{ opacity: 1; -ms-transform: translateX(0%); }
33.333333333333336%	{ opacity: 0; -ms-transform: translateX(-100%); }
}
@-o-keyframes cs_descr_text {
6.125%, 25.885833333333334%	{ opacity: 1; -o-transform: translateX(1%); }
8.75%, 24.573333333333334%	{ opacity: 1; -o-transform: translateX(0%); }
33.333333333333336%	{ opacity: 0; -o-transform: translateX(-100%); }
}
@keyframes cs_descr_text {
6.125%, 25.885833333333334%	{ opacity: 1; transform: translateX(1%); }
8.75%, 24.573333333333334%	{ opacity: 1; transform: translateX(0%); }
33.333333333333336%	{ opacity: 0; transform: translateX(-100%); }
}
 


/* /calculate autoplay *//* hide description & bullets on mobile devices */
@media
only screen and (max-width: 480px),
only screen and (-webkit-max-device-pixel-ratio: 2)      and (max-width: 480px),
only screen and (   max--moz-device-pixel-ratio: 2)      and (max-width: 480px),
only screen and (     -o-max-device-pixel-ratio: 2/1)    and (max-width: 480px),
only screen and (        max-device-pixel-ratio: 2)      and (max-width: 480px),
only screen and (                max-resolution: 192dpi) and (max-width: 480px),
only screen and (                max-resolution: 2dppx)  and (max-width: 480px) { 
.csslider1 > .cs_bullets, .csslider2 > .cs_bullets {
    display: none;
}
}

.phone-specs-items{border-top: 1px solid #eee;}
#phone_specification .items-title{padding: 10px 0;}
.items-text-title{font-size:14px;}
.items-text-info{font-size: 12px;color: #999;padding: 0 0 10px;}
/*# sourceMappingURL=style.css.map */

 

.ui-icon {
	font-size: 16px;
	display: inline-block;
	transform: scale(.7) translateY(20%);
	-ms-transform: scale(.7) translateY(20%);
	-moz-transform: scale(.7) translateY(20%);
	-webkit-transform: scale(.7) translateY(20%);
	font-weight: 500;
	text-indent: 0!important
}

.ui-button .ui-icon,.ui-link .ui-icon {
	margin-left: 10px
}

.ui-button .ui-logo {
	font-weight: 500;
	margin-right: .1rem;
	font-size: .22rem;
	position: relative;
	top: .03rem
}

.short-button {
	line-height: 46px;
	border-radius: 30px;
	padding: 0 24px
}

.ui-button {
	margin: 0;
	line-height: 46px;
	border-radius: 100px;
	text-align: center;
	font-weight: 500;
	font-size: 16px;
	border: none;
	padding: 0 24px;
	box-shadow: none;
	display: inline-block;
	cursor: pointer;
	position: relative;
	top: 0;
	transition: top .5s;
	text-transform: none;
	-moz-transition: top .5s;
	-webkit-transition: top .5s;
	-o-transition: top .5s;
	-ms-transition: top .5s;
}

.ui-button.disabled,.ui-button.disabled:hover,.ui-button:disabled,.ui-button:hover:disabled,.ui-button[disabled],.ui-button[disabled]:hover {
	background: #f5f5f5!important;
	color: #777!important;
	border-color: #ccc!important;
	cursor: not-allowed!important;
	position: static!important;
	box-shadow: none!important
}

.ui-button:hover {
	position: relative;
	top: -6px;
	box-shadow: 0 5px 10px rgba(0,0,0,.2);
	-moz-box-shadow: 0 5px 10px rgba(0,0,0,.2);
	-webkit-box-shadow: 0 5px 10px rgba(0,0,0,.2);
	-o-box-shadow: 0 5px 10px rgba(0,0,0,.2);
	-ms-box-shadow: 0 5px 10px rgba(0,0,0,.2)
}

.ui-button.primary-button {
	border: 1px solid #00ade5;
	background: linear-gradient(150deg,#1e7ff2,#1dc4e4);
	color: #fff
}

.ui-button.icons-button .ui-icon {
	margin-left: 0;
	margin-right: 10px;
	transform: none
}

.ui-button.empty-button {
	border: 1px solid #00ade5;
	color: #00ade5;
	background-color: #fff;
	letter-spacing: unset
}

.ui-button.empty-button:hover {
	background: linear-gradient(150deg,#1e7ff2,#1dc4e4);
	border: 1px solid #00ade5;
	color: #fff
} 

.ui-button.red-button {
	background: linear-gradient(150deg,#eb3349,#f45c43);
	color: #fff;
	border: 1px solid rgba(0,0,0,0)
}

.ui-button.red-empty-button {
	border: 1px solid #e74300;
	color: #e74300;
	background-color: #fff
}

.ui-button.red-empty-button:hover {
	background: linear-gradient(150deg,#eb3349,#f45c43);
	color: #fff;
	border: 1px solid #e74300
} 

.w1200 {
	width: 1200px
}

.mauto {
	margin: 0 auto
}

.search-down {
	-o-box-shadow: 0 0 5px #d3d3d3;
	-ms-box-shadow: 0 0 5px #d3d3d3;
	box-shadow: 0 0 5px #d3d3d3;
	background-color: #fff;
	z-index: 2;
	position: absolute;
	left: 0;
	right: 0
}

.search-info-mod ul img {
	width: 100px;
	height: 100px;
	float: left;
	margin-right: 40px
}

.search-info-mod ul li {
	margin-bottom: 0
}

.search-info-mod ul li+li {
	margin-top: 15px
}

.search-info-mod ul h3 {
	color: #333;
	font-weight: 500;
	font-size: 16px;
	line-height: 30px;
	padding-top: 10px
}

.search-info-mod ul li:hover h3 {
	color: #00ade5
}

 .search-info-mod ul p {
	color: #555;
	font-size: 16px;
	line-height: 24px;
	font-weight: 400
}

 .search-info-mod ul {
	padding-bottom: 32px;
	margin-left: 210px;
	max-width: 720px
}

 .nav-search .search-info-mod li {
	position: relative
}

 .nav-search .search-info-mod .product-state {
	left: 80px;
	top: 0
}

 .nav-search .search-info-mod .product-state:before {
	height: 25px;
	width: 25px;
	top: -29px
}

 .header-wrapper {
	width: 1200px;
	margin: 0 auto;
	max-height: 84px;
	position: static
}
/** .nav li {
	position: static
}

 .nav>li {
	display: inline-block
}

 .nav>li>a {
	font-size: 16px;
	text-decoration: none;
	color: #555;
	cursor: pointer;
	font-weight: 500;
	padding: 0;
	line-height: 64px;
	height: 88px
}**/

 .nav>.nav-item {
	padding: 0 30px
}

 .nav-dropdown {
	position: absolute;
	background-color: #fff;
	z-index: 101;
	opacity: 1;
	top:128px
}

 .nav-dropdown.nav-for-business {
	transform: translateX(-25%)
}

 .nav-icon, .nav-item {
	margin: 0
}

 .nav-icon:hover .nav-dropdown, .nav-item:hover .nav-dropdown {
	display: block!important
}

 .nav-item .nav-text.active, .nav-item .nav-text:hover {
	color: #00ade5;
	font-weight: 500
}

 .nav-icon.active, .nav-icon:hover {
	color: #00ade5;
	font-weight: 700
}

 .nav-dropdown li {
	line-height: 60px;
	position: relative
}

 .nav-dropdown li a {
	padding: 0 25px;
	color: #555;
	font-size: 16px;
	font-weight: 500;
	text-decoration: none;
	display: block;
	text-align: center;
	line-height: 60px;
	border-bottom: 0;
	margin: 0
}

 .nav-dropdown li a:hover {
	background-color: #f7f8f9;
	color: #00ade5
}

 .manage-item .nav-icon {
	padding: 0
}

.border-gradient {
	display: block;
	height: 3px
}

.nav-support .nav-dropdown {
	margin-left: -75px
}

.nav-company .nav-dropdown {
	margin-left: -35px;
	width: 150px
}

 .nav-icon {
	font-weight: 800;
	font-size: 18px;
	position: relative;
	top: 2px
}

 li.nav-icon {
	padding: 0 25px
}

 .nav li.lang-nav {
	padding: 0 10px 0 20px
}

 .search-mod {
	height: 70px
}

 .search-mod>div {
	margin: 0 auto;
	font-size: 14px;
	line-height: 70px
}

 .search-mod>div a {
	color: #00ade5;
	cursor: pointer;
	font-weight: 500;
	line-height: 1.2;
	padding-bottom: 6px;
	border-bottom: 1px solid #fff;
	margin-top: 25px
}

 .nav a .link-text {
	margin-right: 10px
}

 .nav a:hover .link-text {
	padding-bottom: 2px;
	border-bottom: 1px solid #00ade5
}

 .search-mod>div a:hover .ui-icon {
	position: relative;
	right: -10px
}

.ui-icon {
	font-size: 16px;
	display: inline-block;
	transform: scale(.7) translateY(20%);
	-ms-transform: scale(.7) translateY(20%);
	-moz-transform: scale(.7) translateY(20%);
	-webkit-transform: scale(.7) translateY(20%);
	font-weight: 600
}

 .search-mod>div a:hover {
	color: #00ade5
}

.search-mod-input[type=text] {
	border: none;
	color: #333;
	font-size: 16px;
	margin-left: 600px;
	width: 500px;
	box-shadow: none;
	margin-bottom: 0;
	padding: 0;
	font-weight: 400;
	line-height: 20px
}

.search-mod-input[type=text]:focus {
	box-shadow: none;
	color: #333
}

 .search-info-mod {
	border-top: 1px solid #ddd
}

.search-info-mod .more-product {
	text-align: center;
	background-color: #f7f8f9;
	line-height: 70px
}

.search-info-mod .more-product a {
	color: #00ade5;
	font-size: 14px;
	font-weight: 500;
	text-decoration: none
}

.search-info-mod .more-product a:hover .ui-icon {
	position: relative;
	right: -10px
}

.search-info-mod label {
	color: #555;
	font-size: 16px;
	display: block;
	margin-bottom: 0;
	margin-left: 210px;
	line-height: 60px;
	font-weight: 400
}

 .manage-nav .nav-dropdown .ui-button {
	margin: 0 auto;
	width: 223px;
	display: block
}

 .manage-nav .nav-dropdown .ui-button.empty-button:hover {
	top: 0
}

.account-nav .nav-dropdown {
	transform: translateX(calc(-50% + 9px))
}

.lang-nav .nav-dropdown {
	margin-left: -25px
}

.lang-nav .ui-icon {
	font-size: 12px;
	position: relative;
	top: -1px;
	margin-left: 3px
}

  .nav-dropdown .left-nav .nav-silder.active,  .nav-dropdown .left-nav .nav-silder:hover {
	color: #00ade5;background-color: #f2f3f4;display: block;
}

  .nav-dropdown .left-nav .nav-comparison:hover {
	color: #00ade5;
	text-decoration: underline
}

  .left-nav ul {
	padding: 0 0 200px 0;
}

  .right-content a {
	color: #555
}

  .right-content a:hover {
	background-color: #fff;
	color: #00ade5
}

  .right-content li {
	display: inline-block;width: 170px !important;height: 170px !important;
}

  .right-content img {
	width: 120px;
	height: 120px
}

  .right-content {
	width: 900px;
	padding-left: 20px;
	box-sizing: border-box;
	padding-top: 44px;
	height: 450px;
	position: relative
}
li.seeall_pc{
  width: 162px !important;height: 60px !important;
  position: absolute !important;
  right: 190px;
  top: 0;}
  .right-content li {
	float: left;
}
li.seeall_pc:hover, li.seeall_comparison:hover{
  background-color: #fff !important;line-height: 0 !important;
}
li.seeall_pc a:hover, li.seeall_comparison a:hover{background: #fff;}
.seall_text{padding: 0 10px 0 0;}
li.seeall_pc:hover span.seall_text, li.seeall_comparison:hover span.seall_text{border-bottom: 1px solid #00afec;padding:0 0 2px 0;margin: 0 20px 0 0;}
.seeall_pc a, .seeall_comparison a{color: #00afec !important;}
li.seeall{width: 70px !important;height: 30px !important;color: #00afec;float: right;clear: both;background-color: #fff !important;}
li.seeall a{color: #00afec !important;}
li.seeall a:hover{background-color: #fff !important;}
li.seeall_comparison{margin: 0 !important;
  right: 0;width: 200px !important;
  position: absolute !important;
  top: 0;}
.right-content li a {
	padding: 0
}

  .right-content li+li {
	margin: 20px 50px 0 0px;
}

  .right-content li:nth-child(4n+1) {
	margin-left: 0
}

  .right-content li h3 {
	line-height: 1.2;
	color: #777;
	font-weight: 300;
	font-size: 14px !important;
	margin-bottom: 0;
	height: 32px;padding: 5px 0 0 0;
}

  .right-content li:hover h3 {
	color: #00ade5
}

  .right-content .more-product {
	color: #00ade5;
	font-size: 16px;
	font-weight: 500;
	line-height: 1;
	display: inline-block;
	position: absolute;
	right: 0;
	bottom: -20px
}

  .right-content .more-product:hover .ui-icon {
	position: relative;
	right: -10px
}

.product-state {
	width: 25px;
	height: 25px;
	position: absolute;
	border-radius: 100%;
	top: 28px;
	right: 0
}

.product-state:before {
	font-style: normal;
	color: #fff;
	font-size: 10px;
	position: relative;
	top: -24px;
	font-weight: 500;
	display: inline-block;
	transform: scale(.8) translateY(10%);
	-ms-transform: scale(.8) translateY(10%);
	-moz-transform: scale(.8) translateY(10%);
	-webkit-transform: scale(.8) translateY(10%)
}

.product-state.new {
	background: linear-gradient(150deg,#1e7ff2,#1dc4e4)
}

.product-state.hot {
	background: linear-gradient(150deg,#eb3349,#f45c43)
}

.product-state.new:before {
	content: 'New'
}

.product-state.hot:before {
	content: 'Hot'
}

 .manage-nav .nav-dropdown {
	width: 262px;
	box-sizing: border-box;
	padding-bottom: 20px;
	background-color: #f7f8f9;
	right: calc((100vw - 1220px)/ 2)
}

 .manage-nav .nav-dropdown .ui-button+.ui-button {
	margin-top: 10px;
	position: static
}

.manage-nav .nav-dropdown ul {
	padding: 0 20px;
	background-color: #fff;
	max-height: 450px;
	overflow-y: auto
}

.manage-nav .nav-dropdown li {
	padding: 20px 0 18px;
	color: #333;
	position: relative
}

.manage-nav .nav-dropdown li+li {
	border-top: 1px solid #ccc
}

 .manage-nav .nav-dropdown li a {
	padding: 0;
	text-align: left
}

 .manage-nav .nav-dropdown li a:hover {
	background-color: #fff
}

.manage-nav .nav-dropdown li img {
	width: 60px;
	height: 60px
}

.manage-nav .nav-dropdown li h3 {
	color: #333;
	font-size: 14px;
	line-height: 1.2;
	max-width: 122px;
	margin-left: 10px;
	margin-bottom: 0;
	text-align: left;
	display: inline-block;
	vertical-align: middle
}

.manage-nav .nav-dropdown li p {
	font-size: 12px;
	margin-bottom: 0;
	margin-left: 0;
	line-height: 1.2;
	font-weight: 500;
	margin-top: 0;
	text-align: right
}

.manage-nav .nav-dropdown li p.version {
	color: #888;
	text-align: left;
	margin-top: 6px
}

.manage-nav .nav-dropdown li p.total-line {
	color: #333;
	text-align: right;
	margin-top: 0
}

 .manage-nav .nav-dropdown li .remove {
	width: 20px;
	height: 20px;
	display: block;
	border-radius: 100%;
	background-color: #f6f6f6;
	position: absolute;
	right: 0;
	top: calc((100% - 14px)/ 2);
	transform: translateY(-50%);
	color: #777;
	line-height: 20px;
	text-align: center;
	border: 0;
	margin-left: 10px
}

 .manage-nav .nav-dropdown li .remove:hover {
	background-color: #f6f6f6
}

.manage-nav .nav-dropdown .total {
	padding: 20px 0;
	color: #333;
	font-weight: 500;
	font-size: 14px;
	text-align: center;
	line-height: 1.2
}

.manage-nav .nav-dropdown .total label {
	display: inline;
	margin-right: 5px;
	font-weight: 500;
	font-size: 14px
}

.manage-nav .nav-dropdown .total .price,.manage-nav .nav-dropdown .total .unit {
	color: #eb3349
}

.manage-nav .nav-dropdown .ui-button {
	margin: 0 auto
}

.manage-nav .nav-dropdown .ui-button+.ui-button {
	margin-top: 10px
}

 .manage-nav .no-product {
	padding-bottom: 0
}

.manage-nav .nav-dropdown .empty-cart {
	line-height: 100px;
	text-align: center;
	-o-box-shadow: 0 0 5px #d3d3d3;
	-ms-box-shadow: 0 0 5px #d3d3d3;
	box-shadow: 0 0 5px #d3d3d3;
	color: #333;
	font-size: 14px;
	font-weight: 500
}

.manage-nav .product-quantity {
	display: inline-block;
	min-width: 16px;
	border-radius: 100%;
	background: linear-gradient(150deg,#eb3349,#f45c43);
	font-style: normal;
	line-height: 16px;
	font-size: 12px;
	color: #fff;
	font-weight: 500;
	text-align: center;
	position: relative;
	top: -8px;
	left: -5px
}

.manage-nav .product-quantity.dn {
	display: none
}

.gradient-line {
	display: none;
	height: 1px;
	width: 100%;
	box-shadow: 0 8px 12px #000;
	-moz-box-shadow: 0 8px 12px #000;
	-webkit-box-shadow: 0 8px 12px #000;
	-o-box-shadow: 0 8px 12px #000;
	-ms-box-shadow: 0 8px 12px #000;
	position: absolute;
	z-index: 100;
	top: 85px;
	background-color: transparent
}

.gradient-line.imporShow {
	display: block!important
}

.ad-free-shopping {
	display: flex;
	justify-content: center;
	align-items: center;
	color: #777;
	flex-wrap: wrap;
	background-color: #f4f4f4
}

.ad-free-shopping a,.ad-free-shopping span {
	font-weight: 500
}

span.free-orders {
	font-size: 16px;
	padding-left: 0
}

a.free-countries {
	font-size: 14px;
	text-decoration: underline;
	cursor: pointer;
	color: #ccc
}

a.free-countries:hover {
	color: #fff
}

.free-orders-wrap {
	display: block;
	text-align: center;
	width: 100%;
	font-weight: 500;
	position: relative
}

.free-orders-wrap:empty {
	display: none
}

.free-orders-wrap .icon-icon_shipping {
	font-size: 50px;
	font-weight: 500;
	line-height: 0;
	vertical-align: middle;
	padding-right: 0
}

@media only screen and (max-width:500px) {
	a.free-countries {
		margin-bottom: 11px
	}

	span.free-orders {
		border-right: none
	}
}

@media screen and (min-width:1025px) {
	.free-orders-wrap.active span.free-orders {
		border-right: 1px solid #fff
	}
}

.first-load-page-mod {
	position: fixed;
	top: 0;
	bottom: 0;
	left: 0;
	right: 0;
	z-index: 99
}

.diolog-shade {
	width: 100%;
	height: 100%;
	background-color: #000;
	opacity: .4
}
 

.first-load-page-content .ui-close {
	font-size: 24px;
	position: absolute;
	top: 20px;
	right: 30px;
	cursor: pointer
}

.first-load-page-content p {
	font-weight: 400;
	font-size: 16px;
	color: #8c8c8c;
	line-height: 1.4;
	margin-bottom: 15px
}

.first-load-page-content .en-point {
	color: #333
}

.first-load-page-content .de-point {
	margin-bottom: 30px
}

.first-load-page-content a {
	display: block;
	color: #00ade5;
	font-size: 20px;
	font-weight: 500;
	cursor: pointer
}

.first-load-page-content a:hover {
	color: #00ade5;
	text-decoration: underline
}

.first-load-page-content .en-url {
	margin-top: 15px
}

.free-orders.festival,.free-orders.festival-all {
	display: none
}

.ad-free-shopping.festival .free-orders.not-festival {
	display: none
}

.ad-free-shopping.festival .free-orders.festival {
	display: inline
}

.ad-free-shopping.festival.show-all .free-orders.festival {
	display: none
}

.ad-free-shopping.festival.show-all .free-orders.festival-all {
	display: inline
}

.ad-free-shopping .free-orders>span {
	color: #e74330
}

.ad-free-shopping .free-orders .show-details {
	cursor: pointer;
	color: #00ade5
}

.ad-free-shopping .free-orders .show-details:hover {
	color: #00ade5;
	text-decoration: underline;
}

.festival .free-orders-wrap .red-new {
	position: relative;
	margin-right: 10px;
	top: -3px;
	max-width: 58px
}

.festival .free-orders-wrap a:hover, .continue a:hover, #customer-email-fieldset a:hover, .block-dashboard-addresses .block-title a:hover, .box-billing-address a:hover, .box-shipping-address a:hover, .block-dashboard-orders a:hover, #my-orders-table a:hover {
	text-decoration: underline
}

  .right-content li.content-bottom {
	position: absolute;
	width: 100%;
	left: 0;
	bottom: 0;
	text-align: right;
	line-height: 2;
	margin-left: 0
}

  .right-content li.content-bottom a {
	display: inline-block;
	color: #00ade5;
	background: 0 0;
	line-height: 2
}

  .right-content li.content-bottom a+a {
	margin-left: 40px
}

  .right-content li.content-bottom .text {
	font-size: 14px
}

  .right-content ul:after {
	content: '';
	display: table;
	clear: both
}

.text-special-point {
	position: relative
}

body.is-distributor  .nav-item.for-business li:nth-of-type(2),body.is-distributor  .nav-item.nav-flashsale, .map-show-info {
	display: none
}

.manage-nav .cart-fee,.manage-nav .cart-next-discount {
	padding: 0 20px 20px;
	font-size: 12px;
	color: #333;
	font-weight: 400
}

.manage-nav .cart-fee {
	line-height: 1.2;
	text-align: center;
	font-weight: 500;
	margin-top: -12px;
	font-size: 13px
}

.manage-nav .cart-next-discount {
	line-height: 1;
	background-color: #fff;
	text-align: left;
	color: #777;
	font-weight: 500
}

 .show-country-selector {
	display: inline-block;
	vertical-align: middle;
	transform: scale(.46);
	-webkit-transform: scale(.46);
	-moz-transform: scale(.46);
	-ms-transform: scale(.46);
	-o-transform: scale(.46);
	cursor: pointer;
	margin: -9.72px -14px
}

@media (max-width:1320px) and (min-width:1200px) {
	  .right-content {
		width: 840px;
		padding-left: 20px
	}
}

input {
	outline: 0
}

ul {
	list-style-type: none;
	-webkit-padding-start: 0
}

.notice-red {
	color: #f74225 !important;
}

body .icon-moon {
	display: inline-block
}

.igg-hide {
	display: none!important
}

.dn,.hide {
	display: none
}

.l {
	float: left
}

.r {
	float: right
}

.fix {
	*zoom: 1
}

.fix:after {
	display: table;
	content: '';
	clear: both
}

.rel {
	position: relative
}

.sk-button.red-button {
	background: linear-gradient(150deg,#eb3349,#f45c43);
	color: #fff;
	border: 1px solid #f45c43
}

.sk-button {
	display: inline-block;
	height: 48px;
	box-sizing: border-box;
	padding: 0 24px;
	line-height: 46px;
	text-align: center;
	font-size: 16px;
	border-radius: 30px;
	font-weight: 500;
	cursor: pointer;
	position: relative;
	top: 0;
	transition: top .5s;
	-moz-transition: top .5s;
	-webkit-transition: top .5s;
	-o-transition: top .5s;
	-ms-transition: top .5s
}

.sk-button.empty-button {
	color: #00ade5;
	border: 1px solid #00ade5
}

.sk-button .ui-icon {
	margin-left: 10px
}

.sk-button.empty-button:hover {
	background: linear-gradient(150deg,#1e7ff2,#1dc4e4);
	color: #fff
}

.sk-button.empty-red-button {
	border: 1px solid #fff;
	color: #f45c43;
	background: #fff
}

.sk-button.empty-red-button:hover {
	background: linear-gradient(150deg,#eb3349,#f45c43);
	color: #fff;
	border: 1px solid #f45c43
}

.sk-button.primary-button {
	background: linear-gradient(150deg,#1e7ff2,#1dc4e4);
	color: #fff;
	border: 1px solid #00ade5
}

.sk-button.primary-button:hover,.sk-button.red-button:hover {
	position: relative;
	top: -6px;
	box-shadow: 0 5px 10px rgba(0,0,0,.2);
	-moz-box-shadow: 0 5px 10px rgba(0,0,0,.2);
	-webkit-box-shadow: 0 5px 10px rgba(0,0,0,.2);
	-o-box-shadow: 0 5px 10px rgba(0,0,0,.2);
	-ms-box-shadow: 0 5px 10px rgba(0,0,0,.2)
}

.blue-button,.white-button:hover {
	background: linear-gradient(150deg,#1e7ff2,#1dc4e4);
	border: 1px solid #00ade5;
	color: #fff
}

.logo img {
    max-width: 141px;
    height: 46px;
}

.w1200 {
	width: 1200px
}

#main,#main.dark {
	background-color: #fff
}

.header-main {
	height: 80px
}

#logo img {
	max-height: 80px
}

.header-top {
	min-height: 30px
}

.transparent .header-main {
	height: 265px
}

.transparent #logo img {
	max-height: 265px
}

.has-transparent+#main .page-header-wrapper:first-of-type .page-title,.has-transparent+#main>.page-title,.has-transparent+#main>div>.page-title,.has-transparent+.page-title:first-of-type {
	padding-top: 265px
}

.header.show-on-scroll,.stuck .header-main {
	height: 70px!important
}

.stuck #logo img {
	max-height: 70px!important
}

.header-bg-color,.header-wrapper {
	background-color: #fff
}

.header-bottom {
	background-color: #eee
}

.header-main .nav>li>a {
	line-height: 16px
}

.header-bottom-nav>li>a {
	line-height: 16px
}

@media (max-width:549px) {
	.header-main {
		height: 70px
	}

	#logo img {
		max-height: 70px
	}

	#footer-signup {
		margin-top: 30px
	}

	#text-13 {
		padding-top: 0
	}
}

.nav-dropdown {
	font-size: 100;z-index: 9999999;width: 100%;
}
body > div.page-wrapper > header > div > div > div.page-header__content > div > nav > div > div > ul > li.level0.nav-1.first.level-top.parent > a:hover div{
    display: block;
}
.header-top {
	background-color: #303030!important
}

.accordion-title.active,.badge-outline .badge-inner,.cart-icon strong,.has-icon-bg .icon .icon-inner,.is-outline.primary,.logo a,.nav-outline>li.active>a,.primary.is-link,.primary.is-underline,[data-color=primary] {
	color: #00ace6
}[data-text-color=primary] {
	color: #00ace6!important
}

.badge-inner,.banner,.box-badge:hover .box-text,.button.primary:not(.is-outline),.button.submit-button,.button.wc-forward:not(.checkout):not(.checkout-button),.cart-icon:hover strong,.current-dropdown .cart-icon strong,.featured-table .title,.featured-title,.grid-tools a,.has-hover:hover .badge-outline .badge-inner,.has-icon:hover .icon-label,.header-top,.is-outline:hover,.label-new.menu-item>a:after,.nav-box>li.active>a,.nav-box>li>a:hover,.nav-dropdown-bold .nav-column li>a:hover,.nav-dropdown-bold.dark .nav-column li>a:hover,.nav-dropdown.nav-dropdown-bold.dark>li>a:hover,.nav-dropdown.nav-dropdown-bold>li>a:hover,.nav-line-bottom>li>a:before,.nav-line-grow>li>a:before,.nav-line>li>a:before,.nav-pagination>li>.current,.nav-pagination>li>a:hover,.nav-pagination>li>span:hover,.nav-pills>li.active>a,.primary.is-outline:hover,.scroll-to-bullets a,.slider-nav-circle .flickity-prev-next-button:hover .arrow,.slider-nav-circle .flickity-prev-next-button:hover svg,.tagcloud a:hover,button[type=submit],input.button.alt,input[type=button].primary,input[type=reset].button,input[type=submit].primary,input[type=submit]:not(.is-form) {
	background-color: #00ace6
}

.accordion-title.active,.blockUI:before,.cart-icon strong,.cart-icon strong:after,.featured-table,.has-border,.has-hover:hover .badge-outline .badge-inner,.is-outline:hover,.loading-spin,.nav-pagination>li>.current,.nav-pagination>li>a:hover,.nav-pagination>li>span:hover,.nav-vertical.nav-tabs>li.active>a,.primary.is-outline:hover,.processing:before,.scroll-to-bullets a.active,.slider-nav-circle .flickity-prev-next-button:hover .arrow,.slider-nav-circle .flickity-prev-next-button:hover svg,.tagcloud a:hover,blockquote {
	border-color: #00ace6
}

.nav-tabs>li.active>a {
	border-top-color: #00ace6
}

.slider .flickity-prev-next-button:hover .arrow,.slider .flickity-prev-next-button:hover svg {
	fill: #00ace6
}

.badge-inner.on-sale,.button.alt:not(.is-outline),.button.checkout,.button.secondary:not(.is-outline),.icon-label,.secondary.is-outline:hover,.secondary.is-underline:hover,.single_add_to_cart_button,[data-icon-label]:after {
	background-color: #f84225
}

.color-secondary,.secondary.is-link,.secondary.is-outline,.secondary.is-underline,.star-rating span:before,.star-rating:before,.stars a.active,.woocommerce-page .star-rating:before {
	color: #f84225
}[data-text-color=secondary] {
	color: #f84225!important
}

.secondary.is-outline:hover {
	border-color: #f84225
}

.header:not(.transparent) .header-nav.nav>li.active>a,.header:not(.transparent) .header-nav.nav>li.current>a,.header:not(.transparent) .header-nav.nav>li>a.active,.header:not(.transparent) .header-nav.nav>li>a.current,.header:not(.transparent) .header-nav.nav>li>a:hover {
	color: #00ade5
}

.header-nav.nav-box>li.active>a,.header-nav.nav-box>li>a:hover,.header-nav.nav-line-bottom>li>a:before,.header-nav.nav-line-grow>li>a:before,.header-nav.nav-line>li>a:before,.header-nav.nav-pills>li.active>a,.header-nav.nav-pills>li>a:hover {
	color: #fff!important;
	background-color: #00ade5
}

a {
	color: #555
}

.button#place_order,.button.checkout,.single_add_to_cart_button.button,[data-icon-label]:after {
	background-color: #f84225!important
}

.badge-inner.new-bubble {
	background-color: #7a9c59
}

@media screen and (min-width:550px) {
	.products .box-vertical .box-image {
		min-width: 300px!important;
		width: 300px!important
	}
}

.header-main .cart-icon strong,.header-main .header-button>.button.is-outline,.header-main .menu-title,.header-main .nav>li>a>i:not(.icon-angle-down),.header-main .social-icons {
	color: #000!important
}

.header-main .cart-icon strong,.header-main .cart-icon strong:after,.header-main .header-button>.button.is-outline {
	border-color: #000!important
}

.header-main .header-button>.button:not(.is-outline) {
	background-color: #000!important
}

.header-main .current-dropdown .cart-icon strong,.header-main .header-button>.button:hover,.header-main .header-button>.button:hover i,.header-main .header-button>.button:hover span {
	color: #fff!important
}

.header-main .header-button>.button.is-outline:hover,.header-main .menu-title:hover,.header-main .nav>li>a:hover>i:not(.icon-angle-down),.header-main .social-icons a:hover {
	color: #00ade5!important
}

.header-main .current-dropdown .cart-icon strong,.header-main .header-button>.button:hover {
	background-color: #00ade5!important
}

.header-main .current-dropdown .cart-icon strong,.header-main .current-dropdown .cart-icon strong:after,.header-main .header-button>.button:hover {
	border-color: #00ade5!important
}
li.imgmenu{width: 50%;float: left;}
.rd-navbar-fixed .rd-navbar-submenu  li.imgmenu > a{padding: 10px !important;}
.imgmenu p{text-align: center;height: 20px;}
.level1, .clearfix{clear:both;}
.rd-navbar-static .rd-navbar-nav > li.parent li > a{width: 100%;}
.instar_row{max-width: 1200px;margin: 0 auto;}


@media (min-width: 767px) {
  #gradient_con, .diymenu{display: none;}
  .diymenu2{left: calc(50% - 95px) !important;}/** (50% - (box width / 2))**/
  .diymenu a, .diymenu2 a {position: relative;display: block;text-align: left;color: #292929; }
  .rd-navbar-static .rd-navbar-nav > li.parent .rd-navbar-dropdown {
    width: 270px;display: block; }
}
@media (min-width: 992px) {
  .rd-navbar-static .rd-navbar-nav > li.parent .rd-navbar-dropdown {
    width: 270px;display: none; }
  #gradient_con{width: 1200px;height: 460px;overflow: hidden;top: 63px;background-color: #fff;margin: 0 auto;display: block;}
  .left-nav {background-color: #f7f8f9;padding-bottom: 0;position: fixed;width: calc((100vw - 500px) / 2);width: -moz-calc((100vw - 500px) / 2);width: -webkit-calc((100vw - 500px) / 2);left: 0;right: 0;height: 458px;}
  .diymenu{position: absolute !important;right: 0;left: calc(((100vw - 1395px) / 2) + 919px - 100vw) !important;left: -moz-calc(((100vw - 1395px) / 2) + 919px - 100vw) !important;left: -webkit-calc(((100vw - 992px) / 2) + 919px - 100vw) !important;width: 100vw !important;display: block !important;}
  .nav-dropdown .left-nav a {text-align: left;padding-left: calc((100vw - 1010px)/2);padding-left: -moz-calc((100vw - 1010px)/2);padding-left: -webkit-calc((100vw - 1010px)/2);line-height: 70px;display: block;}
  .diymenu a, .diymenu2 a {position: relative;display: block;line-height: 60px;text-align: center;color: #292929; }
  }
  @media (min-width: 1040px) {
    .left-nav {background-color: #f7f8f9;padding-bottom: 0;position: fixed;width: calc((100vw - 600px) / 2);left: 0;right: 0;height: 458px;}
    .diymenu{position: absolute !important;right: 0;left: calc(((100vw - 1350px) / 2) + 919px - 100vw) !important;left: -moz-calc(((100vw - 1350px) / 2) + 919px - 100vw) !important;left: -webkit-calc(((100vw - 1350px) / 2) + 919px - 100vw) !important;width: 100vw !important;display: block !important;}
    .nav-dropdown .left-nav a {text-align: left;padding-left: calc((100vw - 1040px)/2);padding-left: -moz-calc((100vw - 1040px)/2);padding-left: -webkit-calc((100vw - 1040px)/2);line-height: 70px;display: block;}
    .diymenu a, .diymenu2 a {position: relative;display: block;line-height: 60px;text-align: center;color: #292929; }
    }
    @media (min-width: 1080px) {
      .left-nav {background-color: #f7f8f9;padding-bottom: 0;position: fixed;width: calc((100vw - 600px) / 2);width: -moz-calc((100vw - 600px) / 2);width: -webkit-calc((100vw - 600px) / 2);left: 0;right: 0;height: 458px;}
      .diymenu{position: absolute !important;right: 0;left: calc(((100vw - 1300px) / 2) + 919px - 100vw) !important;width: 100vw !important;display: block !important;}
      .nav-dropdown .left-nav a {text-align: left;padding-left: calc((100vw - 1110px)/2);padding-left: -moz-calc((100vw - 1110px)/2);padding-left: -webkit-calc((100vw - 1080px)/2);line-height: 70px;display: block;}
      .diymenu a, .diymenu2 a {position: relative;display: block;line-height: 60px;text-align: center;color: #292929; }
      }
  @media (min-width: 1120px) {
    .left-nav {background-color: #f7f8f9;padding-bottom: 0;position: fixed;width: calc((100vw - 700px) / 2);width: -moz-calc((100vw - 700px) / 2);width: -webkit-calc((100vw - 700px) / 2);left: 0;right: 0;height: 458px;}
    .diymenu{position: absolute !important;right: 0;left: calc(((100vw - 1270px) / 2) + 919px - 100vw) !important;left: -moz-calc(((100vw - 1270px) / 2) + 919px - 100vw) !important;left: -webkit-calc(((100vw - 1120px) / 2) + 919px - 100vw) !important;width: 100vw !important;display: block !important;}
    .nav-dropdown .left-nav a {text-align: left;padding-left: calc((100vw - 1200px)/2);padding-left: -moz-calc((100vw - 1200px)/2);padding-left: -webkit-calc((100vw - 1200px)/2);line-height: 70px;display: block;}
    .diymenu a, .diymenu2 a {position: relative;display: block;line-height: 60px;text-align: center;color: #292929; }
    }
  @media (min-width: 1170px) {
    .rd-navbar-static .rd-navbar-nav > li.parent .rd-navbar-dropdown {
      width: 270px;display: none; }
    #gradient_con{width: 1200px;height: 460px;overflow: hidden;top: 63px;background-color: #fff;margin: 0 auto;display: block;}
    .left-nav {background-color: #f7f8f9;padding-bottom: 0;position: fixed;width: calc((100vw - 700px) / 2);width: -moz-calc((100vw - 700px) / 2);width: -webkit-calc((100vw - 700px) / 2);left: 0;right: 0;height: 458px;}
    .diymenu{position: absolute !important;right: 0;left: calc(((100vw - 1200px) / 2) + 919px - 100vw) !important;left: -moz-calc(((100vw - 1200px) / 2) + 919px - 100vw) !important;left: -webkit-calc(((100vw - 1170px) / 2) + 919px - 100vw) !important;width: 100vw !important;display: block !important;}
    .nav-dropdown .left-nav a {text-align: left;padding-left: calc((100vw - 1200px)/2);padding-left: -moz-calc((100vw - 1200px)/2);padding-left: -webkit-calc((100vw - 1200px)/2);line-height: 70px;display: block;}
    .diymenu a, .diymenu2 a {position: relative;display: block;line-height: 60px;text-align: center;color: #292929; }
    }
    @media (min-width: 1210px) {
    
      .left-nav {background-color: #f7f8f9;padding-bottom: 0;position: fixed;width: calc((100vw - 750px) / 2);left: 0;right: 0;height: 458px;}
      .rd-navbar-static .rd-navbar-nav > li.parent .rd-navbar-dropdown {
        width: 270px;display: none; }
      #gradient_con{width: 1200px;height: 460px;overflow: hidden;top: 63px;background-color: #fff;margin: 0 auto;display: block;}
      .diymenu{position: absolute !important;right: 0;left: calc(((100vw - 1165px) / 2) + 919px - 100vw) !important;width: 100vw !important;display: block !important;}
      .diymenu2{left: calc(50% - 95px) !important;}/** (50% - (box width / 2))**/
      .nav-dropdown .left-nav a {text-align: left;padding-left: calc((100vw - 1200px)/2);line-height: 70px;display: block;}
      .diymenu a, .diymenu2 a {position: relative;display: block;line-height: 60px;text-align: center;color: #292929; }
    }
  @media (min-width: 1390px) {
    .rd-navbar-static .rd-navbar-nav > li.parent .rd-navbar-dropdown {
      width: 270px;display: none; }
    #gradient_con{width: 1200px;height: 460px;overflow: hidden;top: 63px;background-color: #fff;margin: 0 auto;display: block;}
    .diymenu{position: absolute !important;right: 0;left: calc(((100vw - 1150px) / 2) + 919px - 100vw) !important;width: 100vw !important;display: block !important;}
  .left-nav {background-color: #f7f8f9;padding-bottom: 0;position: fixed;width: calc((100vw - 750px) / 2);left: 0;right: 0;height: 458px;}
  .nav-dropdown .left-nav a {text-align: left;padding-left: calc((100vw - 1180px)/2);line-height: 70px;display: block;}
  .diymenu a, .diymenu2 a {position: relative;display: block;line-height: 60px;text-align: center;color: #292929; }
  }
.diymenu a:hover, .diymenu2 a:hover{background-color:#f7f8f9;line-height: 60px;}
.detailed a{color: #666;}
.review-toolbar .pages{display: block !important;position: absolute;margin: 12px 0 0 150px;}
.review-toolbar .pages span.label{display: none !important;}
/**product detail start**/
.product_banner{position: relative;top: 110px;}
.product_banner > div{position: absolute;text-align: left;top: 170px;left: 80px;}
.product_banner > div > p{line-height: 155%;text-indent: 0 !important;}
.product_banner > div > p.product_banner_title{font-size: 45px;color: #111;margin: 0 0 17px 0;}
.product_banner > div > p.product_banner_text{color: #333;font-size: 18px;width: 458px;height: 79px;}

.description_feat_icons{width:100%;/**margin:75px auto 83px;**/margin:0 auto 83px;height: 650px;overflow: hidden;}
.description_feat_icons > div{width:25%;float:left;padding: 30px 0 30px 20px;text-align: left;height: 180px;margin: 0 0 50px 0;}
.description_feat_icons > div > p{text-indent: 0 !important;}
.description_feat_icons > div > p.feat_title{font-size:16px;color:#333;font-weight:normal;padding:18px 0;}
.description_feat_icons > div > p.feat_text{font-size:16px;color:#666;font-weight: 340;}
.m-t-65{padding-top: 65px !important;}
.p-t-30{padding-top: 30px !important;}
.icon_show_status{font-size: 18px;width: 100%; text-align: center;margin: 0 0 87px 0;clear: both;cursor: pointer;background: url(/instar/images/IN-down-Black.png) no-repeat center 8px;text-indent: -80px;}
.icon_show_status:hover{color: #00afec;background: url(/instar/images/IN-down-blue.png) no-repeat center 8px;}
.icon_show_status_down{font-size: 20px;width: 100%; text-align: center;margin: 0 0 40px 0;background: url(/instar/images/IN-up-Black.png) no-repeat center 8px;text-indent: -80px;cursor: pointer;}
.icon_show_status_down:hover{background: url(/instar/images/IN-up-blue.png) no-repeat center 8px;color: #00afec;}
.nopaddingleft{padding-left: 0 !important;}


.product_intro{text-align: center;clear: both;max-width: 1200px;background: #f4f4f4;padding: 0 50px;}
.product_intro_title{font-size: 40px;padding: 65px 0 25px ;}
.product_intro_text{font-size: 18px;color: #333;padding: 0 0 13px 0;margin: 0 auto;line-height: 30px;}
.nobgc{background-color: #fff !important;}
.product_intro_img{margin: 23px auto;text-align: center;}
.p-t-20{padding-top: 20px !important;}
.p-t-55{padding-top: 55px !important;}
.p-t-40{padding-top: 40px !important;}
.p-t-70{padding-top: 70px !important;}
.p-t-75{padding-top: 75px !important;}
.p-t-120{padding-top: 120px !important;}
/**.product_alarm{width:1200px;height: 700px;margin:0 auto;}**/
.product_alarm{width:auto; height: auto; margin:0 auto;}
/**.product_alarm_left{background-color:#f2f3f4;width:650px;float:left;height: 700px;}**/
.product_alarm_left{background-color:#f2f3f4;width: auto;height: auto;float:none}
.product_alarm_left_wrap{width:96%;margin: 0 auto;text-align: center;line-height:25px;}
.product_alarm_right{width:100%;padding:0!important; float:none}
.product_alarm_right img{width:100%}
.alarm_video_pddingtop{padding: 10% 0 20px 0 !important;}
.alarm_video{font-size: 40px;color: #111;padding: 10px 0 40px 0}
.threstorage{justify-content: space-between;display: flex;margin: 6% 0 0 0;}
.storageitem{width:33.33%;float:left;text-align:center;}
.storageitem_title{font-size:16px;color:#666;margin: 10px 0 15px 0;}
.storageitem_text{font-size:16px;color:#666;}
/**.in8015t8_p1{font-size: 30px;padding: 90px 0 50px;}**/
.delivery_content{margin: 34px auto 24px;text-align:center;width:80%;font-size:30px;padding: 66px 0 20px;}
.product_delivery_list > div{width:16%;float:left;padding: 15px 0 30px 20px;text-align:center;}
.product_delivery_list > div > p{font-size:14px;color:#333;font-weight:normal;padding:15px 0;text-indent: 0 !important;}
.in_product_tab{width: 350px;margin: 20px auto 76px;height: 47px;}
.in_product_tab_btn{border:1px solid #00afec;background-color: #fff;color:#00afec;line-height: 47px;border-radius: 23px;width: 140px;height: 47px;float: left;margin: 0 10px;cursor: pointer;text-align: center;}
.in_product_tab_btn:hover, .in_product_tab_btn_cur{color: #fff;background-color: #00afec;}
.mqtt_content{width: 1200px;}
.mqtt_left{width: 500px;}
.mqtt_title{text-align: left;margin: 50px auto 40px;height: 87px;width: 467px;}
.product_color_container{margin: 65px 0 40px 0;}
.product_color_title{font-family: Arial-BoldMT;font-size: 16px;color: #333;margin: 0 0 15px 0;}
.product_color_item_cur, .product_color_item:hover{border: 2px solid #e47712 !important;border-radius: 10px;}
.product_color_list{width: 335px;height: 110px;}
.product_color_list a{width: 106px;height: 106px; padding: 2px;}
.product_color_list :nth-child(1){margin: 0 10px 0 0;}
.product-info-main .overview .value{font-size: 14px;line-height: 18px;color: #666;width: 515px;}
.product-add-form .available{color: #666;font-family: Arial-BoldMT;font-size: 16px;}
.mqtt_tab{width: 1200px;height: 600px;margin: 0 auto;}
.moremqtt{color: #00afec !important;font-size: 18px;}
.moremqtt img{position: relative;top: 3px;left: 5px;}
.mqtt_content_text{width: 490px;height: 314px;text-align: left;line-height: 30px;}
.mqtt_content_text p{text-indent: 0 !important;font-size: 16px;color: #333;}
.tab_entity{height: 46px;width: 450px;margin: 10px auto 0;}
.mqtt_title p{font-size: 45px; color: #333;text-indent: 0 !important;}
.in_mqtt_tab_btn{border:1px solid #00afec;background-color: #fff;color:#00afec;line-height: 46px;border-radius: 23px;padding: 0 30px;
	height: 46px;float: left;margin: 0 10px;cursor: pointer;}
  .in_mqtt_tab_btn:hover, .in_mqtt_tab_btn_cur{color: #fff;background-color: #00afec;}
  .scroll_img_text_items{width: 587px;text-align: left;clear: both;margin: 0 0 30px 0;height: 60px;}
  .scroll_img_text_items_right :nth-child(1){font-size: 16px;font-weight: normal;line-height: 34px;color: #333;}
  .scroll_img_text_items_right :nth-child(2){font-size: 16px;font-weight: normal;line-height: 34px;color: #333;}
  .scroll_img_text_items_left{width: 32px;}
  .scroll_img_text_items_left img{margin: 20px 0 0 0;}
  .ava_links{text-align: left;}
  .ava_links a{margin: 0 25px 0 0;}
  .alarm_text{font-size: 16px;text-indent: 0 !important;width: 100%;height: 149px;margin: 0 auto;}
  .product_alarm_left_wrap a{color: #00afec;margin: 30px 0 40px 0;display: block;}
  .ava_links :nth-child(1){line-height: 44px;text-indent: 0 !important;padding: 0 27px 0 0;font-size: 18px;}
  .ava_iphone{background: url(/instar/images/icon-ios-44-black.png) no-repeat;width: 44px;height: 44px;display: block;}
  .ava_iphone:hover{background: url(/instar/images/icon-ios-44-blue.png) no-repeat;width: 44px;height: 44px;display: block;}
 .ava_android{background: url(/instar/images/icon-Android-44-black.png) no-repeat;width: 44px;height: 44px;display: block;}
 .ava_android:hover{background: url(/instar/images/icon-Android-44-blue.png) no-repeat;width: 44px;height: 44px;display: block;}
  .ava_kindle{background: url(/instar/images/icon-KindleFire-44-black.png) no-repeat;width: 44px;height: 44px;display: block;}
  .ava_kindle:hover{background: url(/instar/images/icon-KindleFire-44-blue.png) no-repeat;width: 44px;height: 44px;display: block;}
  .ava_blackberry{background: url(/instar/images/icon-Blackberry-44-black.png) no-repeat;width: 44px;height: 44px;display: block;}
  .ava_blackberry:hover{background: url(/instar/images/icon-Blackberry-44-blue.png) no-repeat;width: 44px;height: 44px;display: block;}
  .ava_windows{background: url(/instar/images/icon-Windows-44-black.png) no-repeat;width: 44px;height: 44px;display: block;}
  .ava_windows:hover{background: url(/instar/images/icon-Windows-44-blue.png) no-repeat;width: 44px;height: 44px;display: block;}

/**two way talk phone start**/
.scroll-phone h1,.scroll-phone h2,.scroll-phone h3,.scroll-phone h4,.scroll-phone h5,.scroll-phone h6,.scroll-phone li,.scroll-phone ul{margin:0;padding:0;color:#333;text-transform: initial;}.scroll-phone a{color:#00ade5;font-weight:400}.scroll-phone a span{font-weight:400}.scroll-phone a:hover{color:#00ade5;text-decoration:underline}.scroll-phone a.ui-link:hover{text-decoration:none}.scroll-phone .scroll-item{position:relative}.scroll-phone{line-height:1.2;width:100%}.scroll-phone .go-right-arrow{font-size:13px}.scroll-phone .to-cloud{white-space:nowrap}.scroll-phone .to-cloud:hover{color:#00ade5;text-decoration:underline}.scroll-phone .thining{opacity:.5}.scroll-phone .phone-content .phone .hide{display:none}.scroll-phone .show{display:inline-block}.scroll-phone .fixed.phone-position{position:fixed;top:50%}.scroll-phone .phone-position{top:50vh;left:50%;transform:translate(-126%,-50%)}.scroll-phone .phone-position.phone-position-bottom{top:auto;bottom:50vh;transform:translate(-126%,50%)}.scroll-phone .phone-content{position:absolute;width:480px}.scroll-phone .phone{background:transparent center center no-repeat;background-size:100% 100%;display:inline-block;position:relative}.scroll-phone .phone .phone-view{position:relative;z-index:-1}.scroll-phone .phone .dialog-img{position:absolute;top:130px;right:-110px}.scroll-phone .nav{position:absolute;top:50%;right:-40px;transform:translateY(-60%);width:24px}.scroll-phone .nav .number{border-radius:100%;width:24px;height:24px;background:#e7eaec;border:1px solid #a7a7a7;color:#fff;position:relative;color:#e7eaec}.scroll-phone .nav .number span{position:absolute;top:50%;left:50%;transform:translate(-50%,-50%)}.scroll-phone .nav .number.active{border:1px solid #1dc4e4;background:-moz-linear-gradient(120deg,#00afec,#00afec);background-image:linear-gradient(120deg,#1e7ff2,#1dc4e4);color:#fff}.scroll-phone .nav .dots{margin:8px auto;width:2px;background:url(/instar/images/scroll-phone-dots.png) center center repeat-y;height:108px}.scroll-phone .des-content-wrap{padding-left:52%}.scroll-phone .des-content{padding-top:calc((160 / 860) * 100vh);padding-bottom:calc((194 / 860) * 100vh);max-width:587px;height:100vh}.scroll-phone .des-content{font-size:18px;color:#333}@media screen and (min-width:1200px){.scroll-phone .des-content h5.rl-h5{font-size:45px;text-align: left;clear: both;position: relative;top: 70px;margin: 0 0 105px 0;}}.scroll-phone .des-content h3{font-size:45px;font-weight:500;margin-bottom:calc((40 / 860) * 100vh)}.scroll-phone .des-content .notice-line{font-weight:500}.scroll-phone .des-content .des{margin-top: calc((30 / 500) * 100vh);
    font-size: 18px;margin-bottom: 47px;
    text-align: left;
    text-indent: 0 !important;
    line-height: 30px;}.scroll-phone .des-content .info{margin-top:calc((50 / 860) * 100vh);list-style:none}.scroll-phone .des-content .info li{margin-bottom:calc((25 / 860) * 100vh)}.scroll-phone .des-content .info li:last-of-type{margin-bottom:0}.scroll-phone .des-content .info img{margin-right:20px}.scroll-phone .des-content .info div{display:inline-block;max-width:522px;line-height:.22rem}.scroll-phone .des-content .info strong{font-weight:500}.scroll-phone .des-content .info .des-icon{display:inline-block;font-size:30px;vertical-align:top;margin-right:15px}.scroll-phone .des-content .info .des-brand,.scroll-phone .des-content .info .pre-icon{margin-right:15px;display:inline-block;vertical-align:middle}.scroll-phone .des-content .info .des-brand{font-size:30px;color:#333}.scroll-phone .des-content .info .des-brand:nth-of-type(n+5){margin-top:18px}.scroll-phone .des-content .info .des-brand:nth-of-type(5){margin-left:116px}.scroll-phone .des-content .info .des-brand.de{margin-left:132px}.scroll-phone .des-content .info .des-brand:hover{color:#00ade5;text-decoration:none}.scroll-phone .info .ui-link .text{font-weight:400}
/**two way talk phone end**/
/**product detail end**/

/**faq tab start**/
.faq_dl{text-align: left;}

dl,dt,dd,h5,p{
  padding:0px;
  margin:0px;
  font-size:10pt;}
  dl{
  width:90%;
  height:auto;
  display:block;
  overflow:hidden;
  margin:0 auto;
  font-size:10pt;text-align: left;
  line-height:160%;}
  dt,dt a{
    width:100%;font-weight:300;
    display:block;
    color:#333;
    font-size:14px;
    cursor:pointer;
  }
  .faqs{font-size:36px;}
  .faqs_title{font-size:26px;text-align: left;color: #333;}
  .eightauto{width:90%;margin:0 auto;}
  .borderbottomeee{border-bottom: 1px solid #eee;padding: 20px 0;overflow: hidden;}
  .faq_dl dd{padding:20px 0;clear:both;border-bottom: 1px solid #eee;}
  .w70{width:70%;float:left;}
  .w30{width:30%;float:right;    text-align: right;padding: 0 20px 0 0;background: url(/instar/images/IN-plus-gray.png) no-repeat right;color:#fff;}
  .w30:hover{background: url(/instar/images/IN-plus-blue.png) no-repeat right;color:#fff;}
  .w30c{background: url(/instar/images/IN-c-gray.png) no-repeat right;color:#fff;}
  .w30c:hover{background: url(/instar/images/IN-c-blue.png) no-repeat right;color:#fff;}
  .borderbottomeee :nth-child(1){font-size: 18px;font-weight: normal;}
  .faq_cur{color: #00afec;}
  .faq_dl p{font-size: 16px;padding: 0 0 20px;color: #999;}
  .borderbottomeee :nth-child(2){color: #fff;}
/**faq tab end**/

/**video tab start**/
.vd-title1{font-size:36px;padding:40px 0 60px 0;}
.vd-see a{color:#00afec;}
.vd-list{width:100%}
.vd-item{width:390px;float:left;}
div.vd-list :nth-child(2){margin: 0 15px;}
.vd-item :nth-child(1){font-size: 18px;padding: 0 0 30px 0;}
.vd-see span{padding:0 20px 0 0;}
.vd-see{padding: 20px 0;}
.vd-list-p{font-size:16px;padding:20px 0;line-height: 30px;}
#phone_videos .vd-item{width:100%;}
/**video tab end**/
/**downloads tab end**/
.down-1{font-size:26px;padding: 40px 0 70px 0;color: #333;}
.wpic-item{width:281px;height:275px;float:left;margin: 0 0 30px 0;text-align:center;}
.wpic-item img{position: relative;top: 18px;left: 10px;}
.wpic-item :nth-child(2){padding: 35px 0 0 0;}
.three-dl-pic{width: 843px;height: 275px;margin: 0 auto;}
.three-dl-pic a{color:#00afec;text-decoration: underline;line-height: 50px;font-size: 18px;}
#phone_downloads .wpic-item{width: 28%; margin: 0 2.5%;}
#phone_downloads .three-dl-pic a{font-size:12px}
#phone_downloads .dl_bundle_right{width:100%;}
#phone_downloads .dl_bundle_left{width:100%;}
#phone_downloads .dl_bundle{text-align:center;height: 969px;border:none;}
#phone_downloads .vd-left{width:100%;text-align:center;}
#phone_downloads .vd-right{width:100%;text-align:center;}
.dl-two-vds{width:100%;clear:both;margin:30px 0 0 0}
.vds_title{font-size: 36px;margin: 0 0 50px 0;}
.middle_vd{margin: 0 10px;}
.vd-left{float:left;width:50%;}
.vd-right{float:left;width:50%;}
.vd-p{font-size:18px;padding:20px 0;}
.dl_bundle{clear: both;padding: 40px 0;min-height: 570px;}
.dl_bundle a{color:#00afec;text-decoration: underline;}
.dl_bundle_left{float:left;width:30%;text-align: center;line-height: 25px;margin: 0 90px 0 0;}
.dl_bundle_left :nth-child(1){margin: 40px 0 20px 0;}
.dl_bundle_left :nth-child(3){margin: 10px 0;}
.dl_bundle_right{float:left;width:60%;}
.dl_bundle-rp1{font-size: 21px;font-family: Arial-BoldMT;padding: 0 0 35px 0;border-bottom: 1px solid #e8e8e8;text-align: left;}
.dl_bundle-rp2{line-height: 20px;font-size: 14px;padding: 0 0 30px 0;}
.dl_bundle-rp3 a{color: #248F00;padding: 30px 0 15px 0;display: block;}
.dl_bundle-rp4 a{color: #f60;padding: 5px 0 15px 0;display: block;}
.dl_bundle-rp5 a{color: #6699ff;}
.dl-two-vds{width:100%;clear:both;margin:10px 0 0 0}
.vd-p{font-size:16px;padding:20px 0 25px;}
.software_download{text-align: left;font-size: 18px;color: #333;clear: both;padding: 0 30px;}
.software_download p{font-size: 16px; line-height: 25px;}
.software_download :nth-child(1){text-align: center;font-size: 26px; padding: 0 0 49px 0;}
.faq_dl ol li{list-style: inside;}
.dl_bundle dl{width: 100%;}
.dl_bundle dd{font-size: 16px;line-height: 24px;color: #333;}
.dl_bundle p{color: #333;}
/**downloads tab end**/

.limiter-options{border-radius: 0;padding: 10px 35px 10px 15px;appearance: none;-moz-appearance:none;-webkit-appearance:none; -ms-appearance:none;background: url(/instar/images/IN-down-Black.png) no-repeat scroll 43px center transparent !important;}
/**product page slider start**/
.spy{padding: 0 0 300px 0;opacity: 0;}
#spy-1{opacity: 1 !important;}
/**product page slider end**/

/*checkout start*/
.shopping-progress-bar{width: 1200px;margin: 30px auto;height: 60px;}
.shopping-progress-bar-item{float: left;margin: 0 8px;}
.shopping-progress-bar-line{border-bottom: solid 1px #bcbfc8;}
.shopping-progress-bar-item-step{width: 33px;height: 33px;border-radius: 20px;background-color: #bcbfc8;color: #fff;text-align: center;line-height: 33px;position: relative;top: -17px;display: block;}
.shopping-progress-bar-item-step-cur{background-color: #00afec;}
.shopping-progress-bar-item-step-text{text-align: center;position: absolute;margin: 0 0 0 -80px;width: 200px;font-family: ArialMT;}
.w-143{width: 143px;}
.w-348{width: 348px;}
.login_box{width: 1200px;height: 38px;background-color: #f5f5f5;border-radius: 5px;line-height: 38px;padding: 0 0 0 20px;color: #333;font-family: ArialMT;}
.login_box a{color: #00afec;}
.control .input-text, .control .select{font-size: 16px;height: 48px;background-color: #fff !important;}
.control .select{background-color: #f6f6f6 !important;appearance: none;-moz-appearance:none;-webkit-appearance:none; -ms-appearance:none;background: url(/instar/images/IN-down-Black.png) no-repeat scroll 290px center transparent !important;}
.checkout_lastname{position: absolute;top: -56px;left: 338px;}
.checkout_name_input{width: 316px !important;}
.checkout_input_658{width: 658px !important;}
#shopping-cart-table .product-image-container .product-image-wrapper .product-image-photo{width: 63px;height: 73px;}
.shopping_productname{padding-left: 180px;}
.cart-table{padding: 0 !important;}
#block-summary .checkout_input_658{width: 278px !important;}
#block-summary .select{width: 278px !important;appearance: none;-moz-appearance:none;-webkit-appearance:none; -ms-appearance:none;background: url(/instar/images/IN-down-Black.png) no-repeat scroll 250px center transparent !important;font-size: 12px;}
.item-info td.item{width: 400px;}
.top-3{position: relative;top: 3px;}
.relate_product{max-width: 1200px;margin: 0 auto 100px;}
.relate_product_title{font-family: Arial-BoldMT;font-size: 24px;font-weight: normal;letter-spacing: 0px;color: #333;padding: 80px 0 50px;}
.product-item-cart{flex-basis: 33.333% !important;max-width: 33.333% !important;height: 500px !important;}
.product-image-wrapper-relate{width: 320px;height: 300px;padding-bottom: 280px;}
.relate_product .products-grid .product-item:nth-child(3n+4) {border-left: 1px solid #ebebeb;border-right: 1px solid #ebebeb;}
.products-grid .product-item:nth-child(n+4) {border-left: 1px solid #ebebeb; }
#shipping-method-buttons-container button{width: 658px !important;}
.border_bottom_400{border-bottom: 1px solid #c5c5c5;width: 400px;margin: 0 auto;}
.product-item-li{margin: 20px 0 0 0 !important;font-family: ArialMT;}
.product-item-li .details-qty{padding: 10px 0;}
.title_cur{color: #00afec;padding: 54px 0 29px 0;font-family: ArialMT;font-size: 24px;}
#block-shipping-heading{background: url(/instar/images/IN-down-Blue.png) no-repeat 199px 5px;padding: 0 30px 0 0;}
#block-shipping-heading:hover{background: url(/instar/images/IN-down-black.png) no-repeat 199px 5px;padding: 0 30px 0 0;color: #333;}
#block-discount-heading{background: url(/instar/images/IN-down-Blue.png) no-repeat 160px 5px;padding: 0 30px 0 0;}
#block-discount-heading:hover{background: url(/instar/images/IN-down-black.png) no-repeat 160px 5px;padding: 0 30px 0 0;color: #333;}
.noitem_box{width: 1200px;height: 38px;line-height:24px;background-color: #f5f5f5;border-radius: 5px;text-align: left;padding: 10px;}
.noitem_box img{padding: 0px 10px;}
.continue_btn{width: 350px;height: 50px;color: #fff;background-color: #00afec;display: block;border-radius: 20px;line-height: 50px;font-size: 18px;margin: 20px auto 80px;}
.continue_btn:hover{background-color: #49b2eb;color: #fff;}
.minicart-items-wrapper .product-image-wrapper{width: auto;}
.product-item-list{height: 490px;}
.product-item-list .product-item-actions > .actions-secondary{right: 0;}
#select2-limiter-container{padding-left: 10px !important;}
.product-item-description-list a{color: #333 !important;}
.product-item-description-list a:hover{color: #00afec !important;}
.product-item-list-mode  button.action.primary{color: #fff !important; width: 160px;}
.product-item-list-mode .product-item-actions .actions-secondary a {top: 15px !important;left: 60px !important;}
.product-item-list-mode .tocompareli{top: 0px !important;margin: -4px 0 0 20px !important;}
.relate_product .product-item-actions > .actions-secondary{right: 20px !important;}
.opc-block-summary-box{width: 468px;background-color: #f6f6f6;border-radius: 15px;position: relative;right: 68px;}
.totals_item{height: 90px;line-height: 90px;}
.fontsize20{font-size: 20px;}
.totals_item{width: 400px;margin: 0 auto;}
.height-95{height: 95px;}
.apply_bnt{margin: 0 0 0 -12px;width: 160px;}
.field-error{color:red;padding: 11px 0 3px 25px;font-size:12px;background: url(/instar/images/IN-shopping-warning-red.png) no-repeat #fff 0 7px;}
div[name='shippingAddress.company']{clear: both;}
div[name='shippingAddress.telephone']{padding: 0;}
div[name='shippingAddress.lastname']._error{padding: 0 0 15px 0;}
div[name='shippingAddress.lastname']{padding: 0px 0 8px 0;}
div[name='shippingAddress.firstname'] .field-error{float: left;margin: 0 0 7px 0;}
div[name='shippingAddress.lastname'] .field-error{background-color: #fff;position: absolute;top: -11px;left: 338px;background: url(/instar/images/IN-shopping-warning-red.png) no-repeat transparent 0 7px;}
div[name='shippingAddress.postcode'] .field-error{margin: 0 0 7px 0;position: absolute;}
div[name='shippingAddress.postcode'] .warning{margin: 5px 0 0 0;position: absolute;}
div[name='shippingAddress.region_id']{position: relative;left: 338px;padding: 0;}
div[name='shippingAddress.region_id'] .field-error{position: relative;top: -8px;}
div[name='shippingAddress.region_id'] select{position: absolute;top: -56px;}
div[name='shippingAddress.city'] .field-error{position: relative; top: -16px;left: 338px;width: 316px;}
div[name='shippingAddress.city'] ._error{position: relative;}
div[name='shippingAddress.country_id']{clear: both;}
div[name='shippingAddress.street.0']{padding: 8px 0;}
input[name='street[1]']{margin: 8px 0 0 0;}
#customer-email-error span{padding: 2px 0 5px 25px;background: url(/instar/images/IN-shopping-warning-red.png) no-repeat #fff 0 0;}
.red_border{border:1px solid red !important;}
div[name='shippingAddress.city']{width: 316px;padding: 8px 0 0 0;}
#customer-email-fieldset{width: 658px;}
.w-316{width: 316px;}
.payment-methods .payment-group .payment-method{border: 1px solid #eee;border-radius: 10px;padding: 20px;width: 654px;margin: 0 0 20px 0;}
.checkout-payment-method .payment-method-title label div.adyen-sprite.adyen_cc{background: url(../../frontend/TemplateMonster/theme048/en_US/Adyen_Payment/images/logos/cc_border.png) no-repeat;width: 119px;height: 25px;}
.payment-method-content .field .checkout_input_658{max-width: 618px !important;}
.payment-method-content .field .control .select{background: url(/instar/images/IN-down-Black.png) no-repeat scroll 580px center transparent !important;}
.payment-method-content .field .checkout_name_input{max-width: 280px !important;}
.checkout-billing-address{padding: 10px 0;}
.paypal_service{padding: 10px 0 10px 0;}
a.action-help{color: #00afec; padding: 0 0 0 10px;}
.red_star{line-height: 26px;padding: 0 5px 0 0;}
#payment_form_paypal_express .payment-method-note{padding: 15px 0;}
#customer-email-fieldset a{color: #00afec;}
#customer-email-fieldset button.action.primary{height: 32px;}
.payment-option-inner .field .label{display: none;}
.payment-option-inner .field{padding: 0 !important;}
.payment-option-content{display: inline !important;}
#billing-address-same-as-shipping-adyen_cc, #billing-address-same-as-shipping-cashondelivery,
#billing-address-same-as-shipping-purchaseorder, #billing-address-same-as-shipping-banktransfer{z-index: 9;opacity: 1;position: absolute;top: 10px;}
.billing-address-same-as-shipping-block span{padding: 0 0 0 20px;}
.payment-method-billing-address .actions-toolbar .primary{padding: 0 0 30px;}
.payment-method-title .label > div{width: 200px !important;margin: 0 0 0 20px;}
.fontsize24{font-size: 24px;}
.success_box{text-align: center;}
.success_box p{padding: 10px 0;}
.adyen-checkout__checkbox__label{line-height: 20px;}
.succ_info{font-size: 16px;color: #666;font-weight: 300;}
.order_btns{width: 500px; height: 45px;margin: 30px auto 0;overflow: hidden;}
.order_btns a{width: 200px;height: 45px;border: 1px solid #00afec;border-radius: 30px;text-align: center; line-height: 45px;margin: 0 30px 0 0;display: block;}
.create_btn a{color: #00afec;}
.create_btn a:hover{background-color: #00afec;color:#fff;}
.cont_btn a{color: #fff;background-color: #00afec;}
.cont_btn a:hover{background-color: #49b2eb;}
.payment-method-billing-address, .payment-method-billing-address .field-number, #purchase_method_content .field-number , #payment_form_adyen_cc, #payment_form_paypal_express, .transfer_text{padding-left: 20px;}
#amazon_method_content .payment-method-note span{padding: 0 0 0 25px;line-height: 50px;}
#PayWithAmazon{padding: 10px 0 0 24px;}
#customer-email-fieldset .fieldset .actions-toolbar {padding: 16px 0 0 0px;}
.payment-option .payment-option-title{margin-bottom: 0 !important;}
.transfer_text{font-size: 16px;padding: 20px;}
.table-checkout-shipping-method .price{padding: 0 2px;}
.table_cart.totals .mark, .table_cart.totals .mark strong {text-align: right;width: 65%;}
.table_cart.totals .amount {text-align: left;}
.cart-summary-cart{background-color: transparent;margin: 15px 0 0 0;}
.table-checkout-shipping-method td{padding: 0 5px;}
#shopping-cart-table .cart .qty .field{padding: 0;}
.field.choice > input[type=checkbox] + .label span:hover{color: #00afec;}
.checkout-agreements .field.required div.mage-error{left: 20px;top: 100px;}
.form-purchase-order .field.required div.mage-error{top: 60px;}
#shipping-zip-form .field .control input {width: 278px !important;}
#shipping-zip-form  div[name='shippingAddress.region_id']{left:0}
#shipping-zip-form  div[name='shippingAddress.region_id'] select{position: relative;top:0;}
#checkout #shipping div[name='shippingAddress.telephone'] {padding: 15px 0 0 0;}
.minicart-wrapper .counter-number{top: -1px;position: relative;}
/*checkout end*/
/**login start**/
.block-customer-login .block-title strong{text-align: center;font-weight: 400 !important;color: #333;font-size: 30px;padding: 20px 0;}
.login-container .instar{width: 410px;overflow: hidden;}
.login-container .field.custom-label {padding: 18px 0;}
.login-container .field.required input.input-text {width: 410px;}
.login-container .fieldset .actions-toolbar{padding: 0;margin: 20px 0 20px;}
.login-container button.action.primary{width: 410px;height: 48px;font-size: 18px;background-color: #00a6e9;}
.login-container a{color: #00afec;font-size: 16px;font-weight: 300 !important;padding: 0 0 10px 0;display: block;}
.login-container a:hover, .reg_box a:hover{text-decoration: underline;}
.reg_box{width: 527px; margin: 0 auto 50px;}
.page-layout-2columns-left .grid-main {width: 527px;margin: 0 auto 100px;text-align: center;}
.page-layout-2columns-left .grid-main .base{padding: 50px 0 10px;display: block;}
.page-layout-2columns-left .grid-main .note{font-size: 16px;}
.page-layout-2columns-left .grid-main input{margin: 0 auto 20px !important;}
.page-layout-2columns-left .actions-toolbar a.back {padding: 5px 33px 5px;background-color: #fff;color: #00afec;text-align: center;border: 1px solid #00afec;border-radius: 30px;font-weight: 300;}
.pt-20{padding: 20px 0 !important;}
.w200 input{width: 200px !important;}
.field-name-firstname{margin: 0 10px 0 0;}
.reg_box p{text-align: center;font-size: 16px;padding: 0 0 30px 0;}
.reg_box a, .block-dashboard-addresses .block-title a, .box-billing-address a, .box-shipping-address a, .block-dashboard-orders a, #my-orders-table a, .block-addresses-default a{color: #00afec;}
#my-orders-table a.view{padding-right: 8px;}
.reg_box .fieldset.account .control, .reg_box .fieldset.account, .reg_box .fieldset.account .control input{width: 410px;margin: 0 auto 20px;}
.reg_box .actions-toolbar, .reg_box button.action.primary{width: 410px;height: 48px;margin: 0 auto;}
/**login end**/
/**customer center start**/
.f-30{font-size: 30px;}
.page-title{display: none;}
.product-info-main .page-title{display: block !important;}
.account-nav-content .items li{height: 54px;font-size: 16px;width: 248px;line-height: 33px;}
.account-nav-content .items li.current, .account-nav-content .items li:hover{background-color: #00afec;color: #fff;cursor: pointer;}
.account-nav-content .items li:hover a{color: #fff;}
.account-nav .account-nav-content .items{padding: 30px 0 70px 0;}
.block-dashboard-info .block-title, .block-dashboard-addresses .block-title, .block-addresses-default .block-title, .block-addresses-list .block-title{text-align: left;border-bottom: 1px solid #e8e8e8;padding: 0 0 10px 0;}
.block-dashboard-orders .block-title{padding: 0 0 10px 0;}
.block-dashboard-info .block-title strong, .block-dashboard-addresses .block-title strong, .block-dashboard-orders .block-title strong, .block-addresses-default .block-title strong, .box-address-billing .block-title strong, .block-addresses-list .block-title strong{color: #333;}
.block-dashboard-info .box-content p{line-height: 30px;font-size: 16px;}
.block-dashboard-addresses .block-title strong, .block-dashboard-orders .block-title strong{text-align: left;}
.block-dashboard-addresses .block-content .row .col-sm-6, .box-address-billing .block-content .row .col-md-6, .block-dashboard-info .block-content .row .col-md-6{padding-left: 10px;}
.block-dashboard-orders .block-title{margin-bottom: 0 !important;}
.form-edit-account .fieldset{float: left;text-align: left;}
.form-edit-account .actions-toolbar{clear: both;}
.edit_account{text-align: left;border-bottom: 1px solid #e8e8e8;padding: 0 0 14px 0;font-size: 21px;}
.customer-account-edit .form-edit-account{padding: 17px 0 0 0 !important;}
.customer-account-edit .form-edit-account .legend > span{font-size: 16px;font-weight: 300;font-family: Arial-BoldMT;}
.field.choice > input[type=checkbox] + .label span{margin-top: 0 !important;}
.form-edit-account .fieldset .field-name-firstname, .form-address-edit .zip, .form-address-edit .conuntry_contry {margin: 0 25px 0 0;}
.form-edit-account .fieldset input {width: 316px !important;height: 48px;}
.form-edit-account .fieldset .choice {clear: both;text-align: left;}
.form-edit-account .fieldset .field.choice > input[type=checkbox] + .label:before{margin-left: 0;}
.form-edit-account .fieldset .field input{width: 658px !important;}
.form-edit-account .fieldset .field {float: left;}
.form-edit-account .password .password-info{display: none;}
.form-edit-account input, .page-layout-2columns-left .grid-main .form-edit-account input{margin-bottom: 0 !important;}
.form-edit-account button.action.primary{width: 161px;}
.block-addresses-default, .block-addresses-list{text-align: left;}
.form-address-edit{text-align: left;}
.form-address-edit .company, .form-address-edit .telephone, .form-address-edit .additional,  .form-address-edit .zip, .form-address-edit .country, .form-wishlist-items{clear: both;}
.form-address-edit .field-name-firstname{margin-left: 0;margin-right: 15px !important;}
.form-address-edit #firstname, .form-address-edit #lastname, .form-address-edit #zip, .form-address-edit #city{width: 316px !important;}
.form-address-edit #company, .form-address-edit #telephone, .form-address-edit #street_1, .form-address-edit #street_2{width:658px;}
.form-address-edit #company, .form-address-edit #telephone, .form-address-edit #street_1, .form-address-edit #street_2, .form-address-edit select, .form-address-edit .city, .form-address-edit .conuntry_contry{float: left;}
.form-address-edit .field.required div.mage-error{position: relative !important;float: left !important;top: -15px;}
.form-address-edit .choice.billing{clear: both;padding: 20px 0 0 0;}
.form-address-edit .select2-container{max-width: 316px !important;width: 316px !important;float: left;}
.form-address-edit .region .mage-error{position: absolute !important;top: 40px}
.form-address-edit .message-info, .form-address-edit .message-notice, .form-address-edit .message.notice, .form-address-edit .message.info{clear: both;}
.message_instar{text-align: left;font-family: Arial-BoldMT;font-size: 14px;height: 120px;}
.table_title_download{color:#333;text-align: left;border-bottom: 1px solid #e8e8e8;width: 100%;float: left;font-size: 21px;margin: 0 0 20px 0;padding: 0 0 10px 0;}
.products-grid.wishlist .box-tocart .fieldset .wishlist_box-tocart__wrapper_instar{-webkit-flex-direction: column;flex-direction: column;}
.wishlist_box-tocart__wrapper_instar input{width: 38px;height: 25px !important;border-radius: 2px;border: solid 1px #4b4b4b;padding: 0 10px;}
.wishlist_box-tocart__wrapper_instar .field{max-width: 100% !important;}
.page-layout-2columns-left .grid-main .wishlist_box-tocart__wrapper_instar input.qty{margin: 0 10px !important;}
.form-new-agreement{text-align: left;}
.form-new-agreement .note{padding: 15px 0;}
.form-new-agreement .fieldset .actions-toolbar{padding-left:0;margin-top: 30px;}
.form-new-agreement .fieldset .actions-toolbar .secondary{margin: 0 20px 0 0;}
.form-new-agreement .select2-container {max-width: 316px;}
.form-newsletter-manage{text-align: left;padding: 0;}
.form-newsletter-manage .field.choice > input[type=checkbox] + .label:before{margin: 0;}
.form-newsletter-manage .field.choice{margin: 10px 0;}
.form-newsletter-manage .legend > span{font-family: Arial-BoldMT;font-size: 16px;font-weight: normal;color: #333;}
.w-161{width: 161px;}
.wishlist .product-item-inner .box-tocart .product-item-actions{top: 5px !important;}
.qty_box{position: relative;top: -3px;}
.form-address-edit .fieldset .message{width: 658px;height: 38px;margin: 10px 0;line-height: 38px;padding: 0 0 0 10px;}
.reg_box .field.required input.input-text.mage-error{margin-bottom: 0;}
.reg_box .field.required input.input-text#password.mage-error{margin-bottom: 26px;}
/**customer center end**/
/**product detail page start**/
.catalog-product-view .product.attribute{text-align: left;}
.acc_container{width:1200px;margin:0 auto;}
.con_title{font-weight:bold;}
.acc_container td{width:50%;text-align:left;padding: 1% 2.5%;}
.items-desc-info{padding-left: 0 !important;text-indent: 0 !important;font-size: 16px;}
.mg-30{margin: -30px 0 0 0;}
.mj-specs-model .specs-items{border-top: none;}
.mj-specs-model .specs-items .items-title{border-right: none;}
.pd-0{padding: 0 !important;}
.lenses_text p{text-indent: 0 !important;font-size: 16px;padding: 5px 0;line-height: 25px;}
.lenses_title{font-weight: bold;font-size: 22px !important;}
.other_info{margin: 20px 0;}
.other_info_text{line-height: 27px;}
.lenses_img{padding: 30px 0 !important;}
.other_img_list span{padding: 0 10px 0 0;}
.other_img_list{margin: 30px 0 0 0;}
.pt-30{padding-top: 30px;}
.page-main.instar_empty{padding-left: 0;padding-right: 0;}
.catalog-product-view .product.attribute.description .value
/**product detail page end**/
/**single page start**/
.w-1200{width:1200px;margin:0 auto}
.signle_page_menu_box{width:100%;height: 60px;background-color: #e7e7e7;color:#333; font-size:16px; line-height: 60px;}
.signle_page_menu{text-align:right;}
.signle_page_menu a{padding-right:32px;}
.signle_page_title{width: 100%;	height: 170px;background-color: #2c2c2c;line-height: 170px;}
.signle_page_title_text{font-size: 36px;color:#fff;text-align:center;display: block;}
.signle_page_menu a:hover, .menu_cur, .do-col-main a:hover, .sp_item a:hover,.ui-link .text:hover, .ui-link.text:hover{color: #00afec;text-decoration: underline;}
/**.signle_page_menu a:last-child{padding-right: 0;}**/
.do-col-main{max-width: 900px;margin: 10px auto;overflow: hidden;background-color:#fff;padding: 0 0 20px 0;}
.ft-25{font-size:25px}
.ft-16{font-size:16px}
.ft-18{font-size:18px}
.mt-50{margin-top:50px;}
.mt-20{margin-top:20px;}
.lh-24{line-height: 24px;}
.display-block{display:block}
.do-col-main p{margin: 10px 0;}
.do-col-main a{color: #00afec;}
.sp-box{background-color: #F6F6F6;}
.sp-col-main{max-width: 1200px;margin: 20px auto 0;overflow: hidden;background-color:#F6F6F6;padding-bottom: 170px;}
.support_banner{position:relative;text-align:center;}
.sp_info{position: absolute;max-width: 1200px;left: 30%;}
.sp_info_title{margin-top: 60px;font-size: 36px;}
input.sp_search{width: 630px;height: 47px; margin: 20px auto; border: 1px solid #d8d8d8;font-size: 16px;text-align: center;}
.sp_list{background-color:#F6F6F6;}
.sp_item{width: 380px;background-color: #fff;margin: 10px;float: left;height: 240px;text-align: center;}
.sp_title{padding: 50px 0 20px 0;font-weight: bold; font-size: 24px;}
.sp_tip{margin: 0;font-size:16px;}
.sp_item:hover{border:1px solid #00afec;}
.sp_item a{color:#00afec;margin: 30px 0 0 0;display: block;}
.sp_list_two{width:800px;margin:0 auto;}
.distributor-products {padding: 100px 0;  text-align: center;  color: #333;  line-height: 1.4;}
.distributor-products .reo-container {max-width: 1200px; margin: 0 auto;}
.distributor-products .products-title {font-size: 36px;font-weight: 500;}
.distributor-products .products-wrap {margin-top: 72px;font-size: 0;}
.distributor-products .products-wrap .products-item:nth-of-type(3n-2) {margin-left: 0;}
.distributor-products .products-wrap .products-item {padding: 30px;box-shadow: 0 0 10px rgba(158,158,158,.3);display: inline-block;width: 380px;height: 464px;color: #333;margin-left: 30px;vertical-align: top;cursor: pointer;border: 1px solid transparent;box-sizing: border-box;}
.distributor-products .products-item .products-img {width: 240px;}
.distributor-products .products-item .products-name {font-size: 18px;font-weight: 500;margin-top: 22px;}
.distributor-products .products-item .products-des {font-size: 16px;margin-top: 12px;height: 63px;}
.distributor-products .products-item .learn-more { margin-top: 20px;display: block;}
.ui-link , .ui-link .text{ font-weight: 500;}
.ui-href, .ui-link {color: #00ade5;font-size: 16px;cursor: pointer;}
.ui-link .text, .ui-link.text {padding-bottom: 2px;border-bottom: 1px solid transparent;}
.ui-link .ui-icon {position: relative;right: 0;transition: right .3s;}
.ui-button .ui-icon, .ui-link .ui-icon {margin: -6px 0 0 10px;}
.distributor-products .products-links {margin-top: 72px;}
.ui-link .text, .ui-link.text {padding-bottom: 2px;border-bottom: 1px solid transparent;}
.distributor-products .products-links .load-products {margin-left: 90px;}
.contact_box{width:100%;text-align:center;background-color:#f7f8f9;padding: 60px;}
.emailus{border: 1px solid #00afec;border-radius: 10px; padding: 11px 60px;  margin: 0 20px; color: #00afec;}
.emailus:hover{background-color:#00afec;color: #fff;}
.distributor-steps {padding: 100px 0; background-color: #F6F6F6;color: #333;text-align: center;position: relative;clear: both;}
.distributor-steps .reo-container {max-width: 1200px; margin: 0 auto;position: relative;}
.distributor-steps .steps-title { font-size: 36px;font-weight: 500;}
.distributor-steps .steps-list { margin-top: 72px; display: flex;justify-content: space-between;align-items: center;}
.distributor-steps .steps-list .steps-item { position: relative;}
.distributor-steps .steps-item .steps-block {padding: 42px 20px 0; width: 348px;  height: 184px; background-color: #fff; border-radius: 10px; text-align: left;}
.distributor-steps .steps-block .steps-number { padding-bottom: 5px; margin-right: 15px; margin-top: -3px;}
.distributor-steps .steps-block .steps-content, .distributor-steps .steps-block .steps-number { display: inline-block; vertical-align: top;}
.distributor-steps .steps-block .steps-content { padding-top: 3px; max-width: 238px;}
.distributor-steps .steps-block .steps-content, .distributor-steps .steps-block .steps-number { display: inline-block; vertical-align: top;}
.distributor-steps .steps-content .steps-item-title {font-size: 22px;font-weight: 500;margin:0;}
.distributor-steps .steps-content .steps-item-des {margin-top: 12px;font-size: 16px;color:#666;}
.ui-href, .ui-link { color: #00ade5;font-size: 16px;cursor: pointer;}
.distributor-steps .steps-item .steps-arrow {font-size: 20px; font-weight: 600;}
.distributor-products .products-wrap .products-item:hover{border-color:#00ade5}
.choose_title{font-size:30px;font-weight:bold;text-align:center;padding: 50px 0;}
.choose_con{background-color: #fff;margin:10px auto 0;text-align:center;height: 2550px;padding: 0 0 10px 0;}
.choose_us{width:1200px;    height: 490px;margin:0 auto}
.choose_item{width:50%;float:left;margin: 20px 0;}
.ci_img{float: left;margin: 0 5% 0 0;width: 10%;}
.ci_info{float: left;text-align: left;width: 80%;}
.item_title{font-weight:bold;font-size:18px;padding-bottom: 10px;}
.item_info{color:#aaa;margin:0;font-size: 16px;}
.banner_info p{font-size:18px;}
.banner_info{color: #fff; position: absolute;text-align: center;width: 100%;}
.banner_info_title{font-size: 36px !important;padding: 5% 0 1% 0;}
.apply_btn{width: 216px;height: 45px;line-height: 45px;background-color: #00afec; color: #fff; margin: 3% auto 0;display: block;border-radius: 10px;}
#next_content{position: fixed;bottom: 10px;left: 50%;z-index: 11;}
#next_content::before{content: "";display: inline-block; font-family: "Material Icons";text-rendering: auto;-webkit-font-smoothing: antialiased;transform: translate(0, 0);font-size: 35px;line-height: 1;text-indent: 0;width: 40px;height: 40px;position: absolute;top: 50%;left: 50%;margin-top: -18px; margin-left: -18px;color: #292929;transition: 0.3s ease;}
/**single page end**/
/**blog start**/
.instar_row .row > .col-md-9, .instar_row .row > .col-xl-10, .instar_empty .instar_row{    -webkit-flex-basis: 100%;
  -ms-flex-preferred-size: 100%;
  flex-basis: 100%;
  max-width: 100%;}
  .page-title-wrapper-instar{width: 1200px !important;}
  .page-title-wrapper, .posts-list-wrapper {width: 900px; margin: 0 auto;}
.instar_empty [class*='col-md-9']{}
.instar_row .toolbar-products .limiter div.control{width: auto;}
.instar_row .block-posts-list .post-items .post-item{webkit-flex-basis: 100%;
  -ms-flex-preferred-size: 100%;border:none;padding-left: 0;
  flex-basis: 100%;height: 260px;border-bottom: 1px solid #ebebeb;
  max-width: 100%;}
  .instar_empty  .page-title {
    display: block;padding: 50px 0;
}
.instar_empty .block-posts-list .post-items .post-image img{width: 420px;
  height: 210px;}
  .post-content-right {width: 720px;text-align: left; padding: 0 0 0 60px;}
.instar_empty .related-posts, .instar_empty .toolbar-top{display: none;}
.instar_empty .page-layout-2columns-left .grid-main .base{padding: 30px 0;}
.instar_empty .block-posts-list .post-items .post-data{border-top:none;color: #333;}
.instar_empty .block-posts-list .post-items .post-title h3 a {
  font-size: 24px;
  color: #333;
  font-weight: normal;
}
.instar_empty .block-posts-list .post-items .post-link, .instar_empty .block-posts-list .post-items .post-title h3 a:hover{color: #00afec;}
.instar_empty .block-posts-list .post-items .post-title h3 a{font-size: 24px;font-weight: normal;}
.instar_empty .block-posts-list .post-items .post-link:hover{text-decoration: underline;}
.instar_post_img{width: 900px;text-align: center;}
.instar_empty .post-page .post-text{width: 900px;
  margin: 0 auto;}
  .instar_empty .post-page .post-text img{float: none;}
  .instar_empty .post-text p{font-size: 16px;line-height: 23px;
    padding: 10px 0;}
    .instar_empty .post-page {
      padding: 0 0 100px 0;
  }
  .post-data-instar{display: block !important;
    text-align: center;
    width: 900px;
    margin: 0 auto 30px;}
    .signle_page_top{max-width: 1200px;margin: 0 auto;}
/**blog end**/