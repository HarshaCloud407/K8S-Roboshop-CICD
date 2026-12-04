# ---------- Stage 1: build dependencies ----------
FROM python:3.9.25-alpine3.22 AS builder
WORKDIR /app
RUN apk add --no-cache build-base linux-headers pcre-dev
COPY requirements.txt .
RUN pip3.9 install --no-cache-dir --prefix=/install -r requirements.txt

# ---------- Stage 2: runtime ----------
FROM python:3.9.25-alpine3.22
EXPOSE 8080
WORKDIR /app

RUN apk add --no-cache pcre
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop
RUN chown -R roboshop:roboshop /app

COPY --from=builder /install /usr/local
COPY --chown=roboshop:roboshop payment.ini *.py requirements.txt ./

USER roboshop
CMD ["uwsgi", "--ini", "payment.ini"]

# ---------- Alternative: Debian/Ubuntu based (not used) ----------
# FROM python:3.9
# EXPOSE 8080
# WORKDIR /app
# COPY payment.ini ./
# COPY *.py ./
# COPY requirements.txt ./
# RUN pip3 install -r requirements.txt
# CMD ["uwsgi", "--ini", "payment.ini"]

#debian/ubuntu
# FROM python:3.9 
# EXPOSE 8080
# WORKDIR /app
# COPY payment.ini .
# COPY *.py .
# COPY requirements.txt .
# RUN pip3 install -r requirements.txt
# CMD ["uwsgi", "--ini", "payment.ini"]
