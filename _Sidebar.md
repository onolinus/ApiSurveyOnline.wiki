### Authentication
* [POST /auth/token/password](https://github.com/onolinus/ApiSurveyOnline/wiki/POST-auth-token-password)
* [POST /auth/token/passwordhashed](https://github.com/onolinus/ApiSurveyOnline/wiki/POST-auth-token-password-hashed)

### User/Respondent Profile
* [GET /admin/correspondent](https://github.com/onolinus/ApiSurveyOnline/wiki/GET-admin-correspondent)
* [GET /admin/correspondent/{user_id}](https://github.com/onolinus/ApiSurveyOnline/wiki/GET-admin-correspondent-%7Buser_id%7D)
* [GET /user](https://github.com/onolinus/ApiSurveyOnline/wiki/GET-user)
* [GET /user/{user_id}](https://github.com/onolinus/ApiSurveyOnline/wiki/GET-user-%7Buser_id%7D)
* [POST /user/](https://github.com/onolinus/ApiSurveyOnline/wiki/POST-user)
* [PUT /user/{user_id}](https://github.com/onolinus/ApiSurveyOnline/wiki/PUT-user-%7Buser_id%7D)
* [DELETE /user/{user_id}](https://github.com/onolinus/ApiSurveyOnline/wiki/DELETE-user-%7Buser_id%7D)

### Validator|Admin Survey : approve, reject
* [PUT /survey/{answers number}/approve](https://github.com/onolinus/ApiSurveyOnline/wiki/PUT-survey-%7Banswers_id%7D-approve)
* [PUT /survey/{answers number}/reject](https://github.com/onolinus/ApiSurveyOnline/wiki/PUT-survey-%7Banswers_id%7D-reject)

### Validator Survey List & Detail : approve, reject, comment
* [GET /validator/survey](https://github.com/onolinus/ApiSurveyOnline/wiki/GET--validator-survey)
* [GET /correspondent/{correspondent_id}/survey/detail](https://github.com/onolinus/ApiSurveyOnline/wiki/GET-correspondent-%7Bcorrespondent_id%7D-survey-detail)
* [GET /survey/{answers_id}/{answers number}](https://github.com/onolinus/ApiSurveyOnline/wiki/GET-survey-%7Banswers_id%7D-%7Banswers-number%7D)
* [PUT /survey/{answers_id}/{answers number}/approve](https://github.com/onolinus/ApiSurveyOnline/wiki/PUT-survey-%7Banswers_id%7D-%7Banswers-number%7D-approve)
* [PUT /survey/{answers_id}/{answers number}/reject](https://github.com/onolinus/ApiSurveyOnline/wiki/PUT-survey-%7Banswers_id%7D-%7Banswers-number%7D-reject)
* [PUT /survey/{answers_id}/{answers number}/comment](https://github.com/onolinus/ApiSurveyOnline/wiki/PUT-survey-%7Banswers_id%7D-%7Banswers-number%7D-comment)

### Report/Stats
* [GET /stats/lembaga/countuser](https://github.com/onolinus/ApiSurveyOnline/wiki/GET-stats-lembaga-countuser)
* [GET /stats/answers/sent](https://github.com/onolinus/ApiSurveyOnline/wiki/GET-stats-answers-sent)
* [GET /stats/total/summary](https://github.com/onolinus/ApiSurveyOnline/wiki/GET-stats-total-summary)