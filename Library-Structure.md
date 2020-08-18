## What is the end user experience?

* end user has some code that makes some figures
* end user puts these figures (or dataframes) into a list

`import email_project as email`


`# end user supplies this code`

`figure_list = [fig1, fig2, df1, fig3]`

`title_list = ['title1', 'title2', 'title3', 'title'4]`

`caption_list = ['caption1', 'caption2', 'caption3', 'caption4']`

`username = get_username()`

`pwd = get_pwd`

`email_subject = 'hello world'`


`# this is what our library does`
`report = email.generate_report(figure_list, title_list, caption_list, report_name='final.html')`
`mailer = email.setup_email(sender_email, pwd, recipient_list, template='green_theme', embed=True)`
`email.send_email(mailer, email_subject, email_text, report=report)`



## How is the library organized?

email_report/

-- setup.py

-- README.md

-- email_report.py

-- templates/

-- -- green_theme.html

-- -- red_theme.html

-- -- red_stripes.html

-- docs/

-- -- examples.py

-- -- example_html.py


-- tests/

-- -- test_email_report.py



## how is email_project.py organized

`email.setup()`

`-- connect_email()`

`-- determine_email_provider()`

`email.generate_report(figure_list, title_list, caption_list)`

`-- make_html_from_figure`

`-- make_html_from_table`

`-- insert_figures_into_template`

`-- insert_titles`

`-- inserts_captions`


`email.send_email(subject=None, message=None, report=None, schedule=None)`

`-- add_report_to_message`

`-- embed_report_in_email`

